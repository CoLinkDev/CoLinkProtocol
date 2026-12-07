# File Transfer v4

Transfer one or more files and directories between two devices. The control plane is a small set of reliably delivered Business messages; the data plane is HTTPS served by the sender and pulled by the receiver over the LAN or through a [tunnel](../CoLinkServerRESTAPI/tunnel/README.md).

## Message Type

`file.v4.*`

## Minimum Business Protocol Version

v1.19.0

When `file.v4` cannot be used, the sender falls back as described in [Version Selection](#version-selection).

## Design Overview

- **Control plane**: `file.v4.*` Business messages, carried over any available Business transport (direct P2P or Cloud Relay). Every control message except `file.v4.progress` is delivered reliably with a business-level receipt (see [Reliable Control Delivery](#reliable-control-delivery)). A session is not bound to the transport that carried its first message.
- **Data plane**: HTTPS (TLS 1.3, HTTP/1.1) served by the sender and pulled by the receiver. The same HTTP endpoints are used on every route.
- **Routes**: the byte stream that carries the data plane. `lan` is a TCP connection to the sender's P2P service port; `tunnel` is a tunnel allocated by the receiver. The receiver selects the route and switches routes after a failure; HTTP `Range` requests resume the transfer.
- **One session = one transfer.** A session carries one or more top-level items. Each item is a file or a directory tree.
- **Receiver-driven.** The sender only serves the content it offered. The receiver chooses the route, the order of requests, and when the transfer is complete, and it alone decides the [result](#result).

## Roles and Identifiers

| Term | Meaning |
|------|---------|
| Sender | The device that offers content and serves the data plane (TLS and HTTPS server; the tunnel's peer). |
| Receiver | The device that accepts the offer and pulls the data (TLS and HTTPS client; the tunnel's requester). |
| `sessionId` | UUID v4 chosen by the sender. Identifies the session in every message and in data-plane paths. It is not a credential. |
| Top-level item | A file or directory that the user selected on the sender. Every manifest entry belongs to exactly one top-level item. |

## Version Selection

Before sending an offer, the sender determines the effective Business Protocol Version: the lower of its own version and the receiver's advertised `businessVersion`, which MUST have the same major version. It then checks whether a route is available:

- `lan`: the receiver is LAN-available (see [LAN Route](#lan-route)), or
- `tunnel`: [tunnel availability](../CoLinkServerRESTAPI/tunnel/availability.md) reports `available: true`.

| Effective version | A route is available | Content | Behavior |
|-------------------|----------------------|---------|----------|
| ≥ v1.19.0 | Yes | Any | `file.v4` |
| ≥ v1.19.0 | No | Exactly one file | [`file.v3`](file-transfer-v3.md) |
| v1.15.0 – v1.18.x | — | Exactly one file | [`file.v3`](file-transfer-v3.md) |
| below v1.15.0 | — | Exactly one file | [`file.v2`](file-transfer-v2.md) |
| any other case | — | Several items, or a directory | The sender MUST NOT send an offer and reports locally that the content cannot be transferred to this device. A sender MAY instead offer each selected file as a separate `file.v3` or `file.v2` session. |

The decision is made once, before the offer. A session never changes its protocol version. The route check is advisory: the receiver selects the route after accepting, and a session whose routes all fail ends as described in [Route Failure and Budget](#route-failure-and-budget).

## Session Flow

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    Note left of S: Walks the selected items (metadata only)
    S->>R: file.v4.offer { messageId, summary }
    R-->>S: file.v4.receipt { messageId }
    Note right of R: User accepts (or auto-accept)
    R->>S: file.v4.accept { messageId, transferToken }
    S-->>R: file.v4.receipt { messageId }
    Note left of S: Registers /transfer/v4/{sessionId}
    S->>R: file.v4.ready { messageId, certFingerprint, routes }
    R-->>S: file.v4.receipt { messageId }

    alt LAN available
        R->>S: TLS on the P2P service port (pins certFingerprint)
    else Otherwise
        Note right of R: POST /api/v1/tunnels
        R->>S: file.v4.route { messageId, kind: tunnel, tunnelId, attempt }
        S-->>R: file.v4.receipt { messageId }
        Note left of S: Requests a ticket and joins the tunnel
        R->>S: TLS through the tunnel (pins certFingerprint)
    end

    R->>S: GET /transfer/v4/{sessionId}/manifest
    R->>S: GET .../files/{index} and .../batch
    R--)S: file.v4.progress { receivedBytes } (periodic, not receipted)
    Note over S,R: On a data-plane failure the receiver selects a route again and resumes with Range
    Note right of R: Publishes the items
    R->>S: file.v4.result { messageId, outcome, ... }
    S-->>R: file.v4.receipt { messageId }
    Note left of S: Deregisters the endpoint
```

Arrows labeled `TLS` and `GET` are on the data plane. All other arrows are control messages.

## Reliable Control Delivery

Neither transport confirms delivery to the peer device. Cloud Relay drops a message whose target is offline and reports nothing to the sender. P2P envelope IDs and `seq` are scoped to one connection, and are not visible to the Business layer. A message resent over another transport has an unrelated envelope. Delivery is therefore confirmed at the Business layer, in the same way as [text-message receipts](text-message.md#delivery-receipt).

### Rules

Every `file.v4.*` control message except `file.v4.receipt` and `file.v4.progress` is a **reliable message**.

1. **Message ID.** Every reliable message carries `messageId`, a UUID v4 generated by its sender.
2. **Receipt.** After processing a reliable message, its receiver sends `file.v4.receipt` with the same `sessionId` and `messageId`. "Processed" means that the session state has been updated, for example, an offer is recorded as pending. It does not mean that the requested action has completed.
3. **Duplicates.** A receiver deduplicates by `messageId` within a session. A duplicate is not processed again, but the receiver MUST send another receipt.
4. **Retransmission.** Until a receipt arrives, the sender of a reliable message retransmits it with the same `messageId`, the same payload, and the same envelope `correlationId`. Retransmissions SHOULD back off from 2 seconds to at most 30 seconds (recommended: 2, 4, 8, 16, 30, 30, … seconds). A receipt is never retransmitted and never causes another receipt; a lost receipt is recovered by the retransmission of its message.
5. **Route per send.** Each transmission, including each retransmission, is an independent Business send that follows normal route selection (see [Connection Lifecycle & Transport Routing](../ImplementGuide/1-connection-lifecycle-and-transport-routing.md#route-selection)). A receiver MUST accept a control message of a session from any Business transport, as long as it comes from the session's peer device.
6. **One message in flight.** In each direction of a session, a device sends a reliable message only after the previous one has received a receipt, which keeps the messages of a session in order. `file.v4.cancel` is exempt: it MAY be sent at any time, and is processed whenever it arrives. A `file.v4.route` can also be superseded before its receipt arrives (see [Superseded Routes](#superseded-routes)).
7. **Unknown session.** A valid `file.v4.offer` creates a session. Any other reliable message for a session that the device does not know is answered with a receipt carrying `unknownSession: true`, and is not processed. A device that receives such a receipt ends the session locally; if the session was not already terminal, it ends with `colink:transfer.interrupted.v1`, except as described in [Result](#result).
8. **Giving up.** If a reliable message has not received a receipt within the delivery deadline (recommended: 2 minutes from its first transmission), the device ends the session locally with `colink:transfer.peer_unreachable.v1`, except as described in [Result](#result). It then sends `file.v4.cancel` without retransmitting it, since the peer has already proved unreachable.
9. **Tombstones.** After a session becomes terminal, a device SHOULD keep its message IDs for a short period (recommended: 2 minutes), so that it answers late duplicates with ordinary receipts rather than with `unknownSession`.

Sessions are runtime state and do not survive an application restart. A restarted device answers the messages of earlier sessions with `unknownSession: true`.

## Control Messages

All control messages carry `sessionId`. Every message except `file.v4.receipt` and `file.v4.progress` carries `messageId`.

| Message | Direction | Purpose |
|---------|-----------|---------|
| `file.v4.offer` | sender → receiver | Offer content |
| `file.v4.accept` | receiver → sender | Accept, and provide the data-plane token |
| `file.v4.reject` | receiver → sender | Decline the offer |
| `file.v4.ready` | sender → receiver | The data endpoint is registered |
| `file.v4.route` | receiver → sender | Deliver a tunnel for the session |
| `file.v4.route-failed` | sender → receiver | The sender could not use a delivered route |
| `file.v4.cancel` | either | End the session |
| `file.v4.result` | receiver → sender | Final outcome |
| `file.v4.progress` | receiver → sender | Report how much content has been received (not reliable) |
| `file.v4.receipt` | either | Confirm processing of a control message |

### file.v4.offer

```json
{
  "type": "file.v4.offer",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "0c6a4f8e-1d2b-4e3f-9a5c-7b8d9e0f1a2b",
    "summary": {
      "topLevelCount": 2,
      "topLevel": [
        { "name": "Photos", "kind": "dir", "size": 734003200 },
        { "name": "notes.txt", "kind": "file", "size": 12 }
      ],
      "fileCount": 312,
      "dirCount": 9,
      "totalBytes": 734003212,
      "skippedCount": 1
    }
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| sessionId | string | UUID v4, chosen by the sender |
| messageId | string | See [Reliable Control Delivery](#reliable-control-delivery) |
| summary.topLevelCount | number | Number of top-level items |
| summary.topLevel | object[] | The first `min(32, topLevelCount)` top-level items in manifest order: `name` (the item's path segment), `kind` (`file` or `dir`), and `size` (a file's size, or the total size of the files in a directory) |
| summary.fileCount | number | Number of `file` entries in the manifest |
| summary.dirCount | number | Number of `dir` entries in the manifest |
| summary.totalBytes | number | Sum of the sizes of all files |
| summary.skippedCount | number | Number of entries that the sender excluded while walking the items (see [Building the Manifest](#building-the-manifest)). Informational. |

The summary MUST match the manifest (see [Building the Manifest](#building-the-manifest)). The offer expires 60 seconds after its first transmission if neither `file.v4.accept` nor `file.v4.reject` has been processed. The sender then sends `file.v4.cancel` with `colink:transfer.offer_expired.v1`.

### file.v4.accept

```json
{
  "type": "file.v4.accept",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "1d7b5a9f-2e3c-4f4a-8b6d-8c9e0f1a2b3c",
    "transferToken": "base64url-encoded-token"
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| transferToken | string | Session-scoped bearer credential for the data plane. MUST be generated with a CSPRNG, at least 256 bits, encoded as base64url without padding, and unique per session. |

Before accepting, the receiver MUST check that its destination has room for `summary.totalBytes`; otherwise it rejects with `colink:transfer.storage_full.v1`.

### file.v4.reject

```json
{
  "type": "file.v4.reject",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "2e8c6b0a-3f4d-4a5b-9c7e-9d0f1a2b3c4d",
    "reason": "colink:transfer.user_rejected.v1",
    "message": "User rejected the transfer"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| reason | string | Yes | See [Reasons](#reasons) |
| message | string | Yes | Human-readable description for logging and debugging |
| details | object | No | Extensible structured metadata. Receivers MUST ignore unknown keys. |

A rejected session is terminal.

### file.v4.ready

Sent by the sender after it has registered the data endpoint for the session.

```json
{
  "type": "file.v4.ready",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "3f9d7c1b-4a5e-4b6c-8d8f-0e1a2b3c4d5e",
    "certFingerprint": "sha256:a1b2c3d4e5f6...",
    "routes": ["lan", "tunnel"]
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| certFingerprint | string | SHA-256 over the DER-encoded certificate of the sender's data endpoint, formatted as `sha256:<lowercase-hex-digest>` |
| routes | string[] | Route kinds that the sender can serve for this session at this time. Defined values: `lan`, `tunnel`. `p2p` is reserved. A receiver ignores unknown values. |

The sender includes `lan` when its LAN service is running, and `tunnel` when it is signed in to the Cloud and supports tunnels.

### file.v4.route

Sent by the receiver after it has allocated a tunnel for the session.

```json
{
  "type": "file.v4.route",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "4a0e8d2c-5b6f-4c7d-9e9a-1f2b3c4d5e6f",
    "kind": "tunnel",
    "tunnelId": "a1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
    "attempt": 1
  }
}
```

| Field | Type | Description |
|-------|------|-------------|
| kind | string | `tunnel`. Other values are reserved. |
| tunnelId | string | Present when `kind` is `tunnel` |
| attempt | number | Positive integer, starting at 1 and increased by 1 for every `file.v4.route` that the receiver sends in the session |

The sender processes a `file.v4.route` only if its `attempt` is higher than that of every route it has processed in the session. It answers an older or equal `attempt` with a receipt and otherwise ignores it, so that a delayed copy of an earlier route never replaces a newer one.

A sender that receives a `kind` it does not support responds with `file.v4.route-failed` (`colink:transfer.route_unsupported.v1`). The LAN route needs no control message.

### file.v4.route-failed

Sent by the sender when it cannot use a route delivered with `file.v4.route`.

```json
{
  "type": "file.v4.route-failed",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "5b1f9e3d-6c7a-4d8e-8f0b-2a3c4d5e6f7a",
    "tunnelId": "a1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
    "reason": "colink:transfer.route_failed.v1",
    "message": "Ticket request failed with 7005"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| tunnelId | string | When the route was a tunnel | The tunnel that failed |
| reason | string | Yes | `colink:transfer.route_failed.v1` or `colink:transfer.route_unsupported.v1` |
| message | string | Yes | Human-readable description |

The sender sends `route-failed` only for the current route. A receiver ignores a `route-failed` for a tunnel that it has already abandoned.

### file.v4.cancel

Either side MAY cancel at any time after sending or receiving the offer.

```json
{
  "type": "file.v4.cancel",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "6c2a0f4e-7d8b-4e9f-9a1c-3b4d5e6f7a8b",
    "reason": "colink:transfer.user_cancelled.v1",
    "message": "User cancelled the transfer"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| reason | string | Yes | See [Reasons](#reasons) |
| message | string | Yes | Human-readable description |
| details | object | No | Extensible structured metadata. Receivers MUST ignore unknown keys. |

Processing a cancel makes the session terminal. The sender deregisters the data endpoint and closes the session's data connections and tunnel. The receiver deletes its staging directory and publishes nothing. Once the receiver has started publication (see [Staging and Publication](#staging-and-publication)), the session can no longer be cancelled: a cancel is receipted and ignored, and the receiver completes publication and sends `file.v4.result`.

### file.v4.result

Sent by the receiver when the transfer has ended and publication is complete. It is the single authoritative completion signal.

```json
{
  "type": "file.v4.result",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "7d3b1a5f-8e9c-4f0a-8b2d-4c5e6f7a8b9c",
    "outcome": "partial",
    "reason": "colink:transfer.generic.v1",
    "message": "1 file could not be transferred",
    "counts": { "files": 312, "dirs": 9, "succeededFiles": 311, "failedFiles": 1, "failedDirs": 0 },
    "failures": [
      { "index": 57, "reason": "colink:transfer.source_changed.v1" }
    ],
    "failuresTruncated": false
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| outcome | string | Yes | `success`, `partial`, or `failed` |
| reason | string | Unless `success` | The session-level cause, or `colink:transfer.generic.v1` when only individual entries failed |
| message | string | No | Human-readable description |
| counts | object | Yes | `files`, `dirs`, `succeededFiles`, `failedFiles`, `failedDirs` |
| failures | object[] | Yes | `{ index, reason }` for each failed entry, in index order, at most 1000 entries. Empty for `success`. |
| failuresTruncated | boolean | Yes | `true` when `failures` was cut at 1000 entries |

| Outcome | Meaning |
|---------|---------|
| `success` | Every entry was transferred and every top-level item was published |
| `partial` | At least one top-level item was published, and at least one entry failed |
| `failed` | Nothing was published |

The sender adopts the result as the final state of the session. Without a result, a sender MUST NOT report success.

### file.v4.progress

Sent by the receiver so that the sender can show the progress of the transfer. The sender cannot measure it from the data plane, where resumptions, retries, and tar framing make the served bytes differ from the content received.

```json
{
  "type": "file.v4.progress",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "receivedBytes": 734003200
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| receivedBytes | integer | Yes | File content received for the session so far, in bytes |

`receivedBytes` is the sum, over the manifest's file entries, of the highest byte offset that the receiver has written to staging for that entry, at most the entry's manifest size. Data received again after a resumption, a restart of a file, or a checksum retry is therefore not counted twice, and the value never decreases within a session. It does not include the manifest, HTTP framing, or tar headers.

`file.v4.progress` is not a reliable message:

- It carries no `messageId`, is not answered with a receipt, and is never retransmitted. A lost progress message is replaced by the next one.
- It is not subject to rule 6 of [Reliable Control Delivery](#reliable-control-delivery): it MAY be sent while a reliable message is in flight.
- Like every other send, it follows normal route selection. Copies may arrive out of order.

Rules:

- The receiver sends it while the session is `transferring`, only when `receivedBytes` has changed since its last progress message, and at most once per interval (recommended: 1 second). It stops when publication starts. The final amount is reported by [`file.v4.result`](#filev4result).
- The sender ignores a progress message for an unknown or terminal session, or from a device that is not the session's peer, and sends nothing in reply.
- The sender keeps the highest `receivedBytes` it has received for the session and MUST NOT let the displayed progress move backwards when copies arrive out of order. It caps the value at `summary.totalBytes`.
- Like any control message from the receiver, it counts as activity for the sender's idle timeout (see [Session States and Timers](#session-states-and-timers)).
- Progress is informational. The sender MUST NOT derive the outcome of the session from it.

### file.v4.receipt

```json
{
  "type": "file.v4.receipt",
  "payload": {
    "sessionId": "5f0c2e1a-8f3b-4c7d-9a6e-1b2c3d4e5f60",
    "messageId": "0c6a4f8e-1d2b-4e3f-9a5c-7b8d9e0f1a2b"
  }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| messageId | string | Yes | The `messageId` of the processed message |
| unknownSession | boolean | No | `true` when the session is unknown (see rule 7 of [Reliable Control Delivery](#reliable-control-delivery)). Absent means `false`. |

## Route Selection

The receiver selects the route after it has processed `file.v4.ready`, and again after every data-plane failure.

The receiver uses only routes that `routes` contains and that are usable:

| Route | Usable when |
|-------|-------------|
| `lan` | The sender is LAN-available |
| `tunnel` | Tunnel availability reports `available: true` |

- If no route is usable, the session fails with `colink:transfer.no_route.v1`.
- The receiver derives LAN availability from its local state, without a probe.
- The receiver tries one route at a time. It does not race LAN and tunnel connections.
- Which usable route the receiver tries, and whether it retries a route that has failed, is left to the implementation within the [recovery budget](#route-failure-and-budget). See [Connection Lifecycle & Transport Routing](../ImplementGuide/1-connection-lifecycle-and-transport-routing.md#file-transfer-v4-routes) for the recommended policy.

### LAN Route

LAN availability is defined by [Connection Lifecycle & Transport Routing](../ImplementGuide/1-connection-lifecycle-and-transport-routing.md#terminology): the peer is in an eligible membership state (`alive` or `suspect`) and has a currently usable LAN endpoint. A direct P2P WebSocket does not need to be open.

The receiver connects to the sender's P2P service port at that endpoint (the port advertised in the mDNS `_colink._tcp.local.` SRV record). The TCP connection and TLS handshake SHOULD time out after 3 seconds. A connection failure, a timeout, a TLS handshake failure, or a certificate pin mismatch is a LAN route failure.

### Tunnel Route

The session uses tunnels as defined in [Tunnels](../CoLinkServerRESTAPI/tunnel/README.md#rules-for-business-protocols):

| Rule | `file.v4` definition |
|------|----------------------|
| End-to-end protection | TLS and HTTPS as in [Data Plane](#data-plane). The receiver is the TLS client and pins `certFingerprint`; the sender is the TLS server and checks `transferToken`. |
| Delivery | The receiver allocates the tunnel, naming the sender as the peer, and delivers it with `file.v4.route`. The sender requests its own ticket and connects. The delivery is bounded by the tunnel's ticket exchange deadline (see [Superseded Routes](#superseded-routes)). |
| Use of tunnels | Each route attempt uses a new tunnel, allocated by the receiver. A session uses at most one tunnel at a time. When the sender processes a `file.v4.route` for a new tunnel, it abandons the previous tunnel of the session. A device that abandons a tunnel that has not paired SHOULD [cancel](../CoLinkServerRESTAPI/tunnel/cancel.md) it. |
| Failure handling | The receiver treats any tunnel failure as a route failure: allocation or ticket errors other than `7007`, pairing failure, close codes, TLS failure, or data-plane errors. `7007` is handled as in [Route Failure and Budget](#route-failure-and-budget). The sender reports its own failures with `file.v4.route-failed`. |

The receiver connects to the tunnel node before or while sending `file.v4.route`. Ticket handling, reconnection before pairing, and close codes follow [Client Behavior](../CoLinkServerRESTAPI/tunnel/README.md#client-behavior).

#### Superseded Routes

The sender can obtain a ticket only before the tunnel's ticket exchange deadline. The receiver learns it from `exchangeExpiresInMs` in the allocation response, and computes the local deadline as defined in [Deadlines](../CoLinkServerRESTAPI/tunnel/README.md#deadlines). Therefore:

- The receiver retransmits a `file.v4.route` only until that tunnel's local exchange deadline. If the tunnel has not paired by then, the route is **superseded**: the receiver stops retransmitting it, abandons and cancels the tunnel, and treats it as a route failure. This is not a delivery failure under rule 8 of [Reliable Control Delivery](#reliable-control-delivery).
- A superseded route is no longer in flight, so the receiver may send its next `file.v4.route` without waiting for the receipt of the superseded one. A late receipt for it is ignored.
- If the sender still receives the superseded route, its `attempt` decides whether it is processed (see [file.v4.route](#filev4route)). A route that the sender processes but cannot use is reported with `file.v4.route-failed`, which the receiver ignores for an abandoned tunnel.

### Route Failure and Budget

After a route failure, the receiver selects a route again and resumes the transfer (see [Resumption](#resumption)). Each session has one recovery budget, which the receiver MUST enforce:

- The session fails with `colink:transfer.route_failed.v1` if no data-plane progress has been made for a bounded period (recommended: 60 seconds) across all attempts, or if the number of route attempts exceeds a bounded limit (recommended: 8).
- Progress means receiving manifest or file bytes.
- Tunnel allocations SHOULD be backed off. The receiver SHOULD [cancel](../CoLinkServerRESTAPI/tunnel/cancel.md) every abandoned tunnel that has not paired, so that it does not keep counting toward the account's quota.

**Quota wait.** An allocation that fails with `7007` (the account's tunnel quota is temporarily exhausted) is not a route failure. The receiver retries the allocation with backoff (recommended: from 2 seconds to at most 30 seconds). Time spent waiting for quota does not count as a route attempt and does not count toward the no-progress period. The total quota wait of a session MUST be bounded (recommended: 5 minutes); when it is exceeded, the session fails with `colink:transfer.route_failed.v1`. The user can cancel the session at any time.

When the session fails, the receiver publishes what succeeded and sends `file.v4.result` (see [Result](#result)).

## Data Plane

### Endpoint and TLS

The sender serves the data plane:

- on its P2P service port, for the `lan` route; and
- on the tunnel byte stream, for the `tunnel` route, as the TLS server.

| Parameter | Requirement |
|-----------|-------------|
| Protocol | TLS 1.3 only, then HTTP/1.1 |
| Certificate | Self-signed, ECDSA P-256, key pair generated with a CSPRNG. The certificate MAY be generated per session or per application lifecycle, and MAY be shared with the `file.v3` and `camera.v2` endpoints. |
| Validation | The receiver MUST NOT use CA chain, hostname, or validity-period validation. It MUST compare the SHA-256 hash of the DER certificate presented by the server with `certFingerprint`, and abort the connection on mismatch. |
| Cipher suites | MUST support `TLS_AES_128_GCM_SHA256` and `TLS_AES_256_GCM_SHA384`. SHOULD support `TLS_CHACHA20_POLY1305_SHA256`. |

On the P2P service port, port multiplexing and anti-downgrade follow [File Transfer v3](file-transfer-v3.md#port-multiplexing-and-anti-downgrade). The receiver MUST NOT send a plaintext request to a `/transfer/v4/` path, and the sender MUST reject such a request on its plaintext handler with `421 Misdirected Request`.

### Requests

Every request carries `Authorization: Bearer <transferToken>`. The receiver sends its requests one at a time on one connection, and reuses the connection with keep-alive.

| Request | Response |
|---------|----------|
| `GET /transfer/v4/{sessionId}/manifest` | The [manifest](#manifest) (`application/json`) |
| `GET /transfer/v4/{sessionId}/files/{index}` | The bytes of the file entry `index`. Supports `Range` and `If-Range`. |
| `GET /transfer/v4/{sessionId}/batch?from={i}&to={j}` | A [batch](#batch) of the file entries with `i ≤ index < j` |

| Status | Condition |
|--------|-----------|
| `200 OK` | Full manifest, file, or batch |
| `206 Partial Content` | A satisfiable range of a file |
| `400 Bad Request` | Malformed path, index, or query |
| `401 Unauthorized` | Missing, malformed, or wrong token |
| `404 Not Found` | Unknown or deregistered session, or an index that is out of range or is not a `file` entry |
| `410 Gone` | The file no longer matches its manifest entry, or can no longer be read |
| `416 Range Not Satisfiable` | Unsatisfiable range |
| `421 Misdirected Request` | Request on the plaintext handler |

- **One connection per session.** When an authenticated request of a session arrives on a new connection, the sender MUST close any other data connection of that session. The newest connection always wins, so a half-open connection from an earlier route never blocks a resumed transfer.
- **Content.** The sender serves only entries listed in the manifest, addressed by index. It never resolves a path supplied by the receiver.
- **Validators.** Each file response carries a strong `ETag` that changes whenever the file's size or modification time changes. Range requests SHOULD carry `If-Range` with that ETag.
- **Source changes.** Before serving a file, the sender checks that its size and modification time still match the manifest entry; otherwise it responds `410 Gone`. If the file changes while it is being served, the sender closes the connection. The sender opens files without following symbolic links.

### Manifest

```json
{
  "entries": [
    { "path": "Photos", "kind": "dir" },
    { "path": "Photos/a.jpg", "kind": "file", "size": 1048576, "mtime": 1763800000000, "checksum": "none:none" },
    { "path": "notes.txt", "kind": "file", "size": 12, "mtime": 1763800000000, "checksum": "none:none" }
  ]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| entries | object[] | Yes | All entries. The index of an entry is its array position (0-based). |
| path | string | Yes | Relative path (see [Paths](#paths)) |
| kind | string | Yes | `file` or `dir` |
| size | number | For files | Size in bytes, 0 … 2⁶³−1 |
| mtime | number | For files | Modification time in Unix milliseconds |
| checksum | string | For files | See [Checksums](#checksums) |

- The manifest is strict UTF-8 JSON without BOM. A missing required field, a wrong type, or a `kind` other than `file` or `dir` makes the manifest invalid. Unknown fields are ignored.
- Every directory is listed explicitly, including empty directories. A directory entry precedes every entry below it. No entry is below a `file` entry.
- The top-level items are the entries whose path has one segment, in manifest order.
- The manifest contains at least one entry and MUST match the offer's summary. Limits: at most 100,000 entries and 16 MiB.
- The sender serves identical manifest bytes for the whole session.

A manifest that is invalid, exceeds the limits, or does not match the summary fails the session with `colink:transfer.manifest_invalid.v1`.

### Batch

A batch carries many small files in one response, so that each file does not cost a request round trip.

- The response is a POSIX pax tar stream (`application/x-tar`) of the `file` entries with `from ≤ index < to`, in index order. Directory entries in the range are not included; the receiver creates directories from the manifest.
- Each tar entry's path MUST be the entry's manifest path and its size MUST be the manifest size. The receiver MUST check both against the manifest and stop processing the batch on a mismatch.
- A file that cannot be served (as for `410 Gone`) is omitted. The receiver requests every file of the range that is missing from the archive with `GET .../files/{index}` to learn its status.
- The receiver chooses which files to batch. It SHOULD batch files smaller than 1 MiB and SHOULD bound a batch (recommended: at most 1000 files or 64 MiB).
- A batch is not resumable. After an interruption, the receiver keeps the files that it received completely, and requests the rest again.

### Resumption

The receiver keeps every file's staged bytes across route failures. After switching routes, it continues with the first incomplete file:

- for a single file, with `Range: bytes=<staged length>-` and `If-Range`; a `200` response means that the file changed, and the receiver restarts it from the beginning.
- for a batch, from the first file that was not completely received.

The manifest is fetched once per session. A later attempt does not fetch it again.

### Checksums

Each file entry carries an algorithm-qualified `checksum`. Algorithms and their minimum versions follow [Checksum Algorithm Versioning](file-transfer-v3.md#checksum-algorithm-versioning). Integrity on the data plane is already provided by TLS.

- The default is `none:none`. Senders SHOULD use `none` unless a specific purpose requires an end-to-end checksum of the file content.
- When the sender uses an algorithm other than `none`, it computes the checksums after the offer is accepted and before it sends `file.v4.ready`.
- The receiver verifies a checksum after the file is complete. On a mismatch, it downloads the file once more from the beginning. If the checksum still does not match, the file fails with `colink:transfer.checksum_mismatch.v1`.

## Building the Manifest

Before the offer, the sender walks the selected items, reading metadata only, and fixes the manifest's entries and the summary. Checksums other than `none` are filled in later (see [Checksums](#checksums)).

- It includes regular files and directories. A selected item that is a symbolic link is resolved once, when the walk starts. Below the selected items, the sender does not follow symbolic links, junctions, or reparse points, and skips them together with devices, FIFOs, and sockets.
- It excludes names that violate the [path grammar](#paths), and entries that it cannot read.
- It counts every excluded entry in `summary.skippedCount`, and SHOULD show the user which entries were excluded.
- If no entry remains, the sender does not send an offer and reports locally that there is nothing to transfer.

### Paths

Paths are checked by the sender before the offer and by the receiver when it validates the manifest.

- Unicode NFC, `/` as the only separator, relative, 1–64 segments, at most 1024 UTF-8 bytes in total, each segment 1–255 UTF-8 bytes.
- A segment MUST NOT be `.` or `..`, MUST NOT end with `.` or a space, MUST NOT contain U+0000–U+001F, U+007F, or any of `\ : * ? " < > |`, and MUST NOT be a Windows reserved device name (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`, case-insensitive, with or without an extension).
- Two entries whose paths are equal after NFC and ASCII case folding (A–Z to a–z) conflict, and make the manifest invalid.
- The receiver's file system may treat further names as equal. The receiver creates every staged entry with no-replace semantics. An entry that collides with an earlier entry on the target file system fails with `colink:transfer.name_conflict.v1`, together with every entry below it.

## Staging and Publication

- The receiver writes everything under a staging directory that it owns on the destination volume, for example `<destination>/.colink-partial-<sessionId>/`. It never creates symbolic links.
- The receiver MUST stop writing a file at its manifest size. A response that carries more data is a data-plane error.
- The receiver SHOULD apply each file's `mtime`. Other metadata is not transferred.
- When the transfer has ended, the receiver publishes each top-level item that has at least one successful entry, by moving it from staging to the destination with a no-replace rename. If the name exists, the receiver publishes the item under another name and never replaces the existing item. A directory is published even if some entries in it failed; those entries are absent and listed in the result.
- Publication starts with the first rename, and from then on the session runs to its result. A session cancelled before publication publishes nothing. In every terminal state, the receiver deletes the remaining staging directory.
- Running out of storage fails the session with `colink:transfer.storage_full.v1`.

## Result

The receiver decides the result exactly once, when the transfer has ended, and sends it after publication:

- An entry fails individually when it collides on the target file system or cannot be written, and a file also when it receives `410 Gone` or fails checksum verification twice. The receiver continues with the other entries.
- The session fails as a whole when the manifest is invalid, the storage is full, the recovery budget is exhausted, or no route is available. Entries that already succeeded are still published, and the outcome is `partial` or `failed`.
- Neither side retries a session after its result.
- Once the receiver has sent `file.v4.result`, its outcome is final. If the result reaches the delivery deadline or is answered with `unknownSession: true`, the receiver ends the session locally with that outcome and does not send `file.v4.cancel`.

## Session States and Timers

Each side runs one state machine per session. Every state has a bounded exit, so a session never waits indefinitely.

| Side | State | Exit |
|------|-------|------|
| Sender | `offered` | accept, reject, cancel, or offer expiry (60 seconds) |
| Sender | `serving` | result, cancel, or sender idle timeout |
| Receiver | `pending` | user decision, cancel, or offer expiry |
| Receiver | `connecting` (`lan` or `tunnel`) | route established, or route failure within the recovery budget |
| Receiver | `transferring` | transfer ended, cancel, or route failure |
| Receiver | `publishing` | publication complete (cancel is ignored) |
| Receiver | `finalizing` | result receipted, or delivery deadline |

- A reliable message that receives no receipt ends the session as in rule 8 of [Reliable Control Delivery](#reliable-control-delivery).
- The sender's idle timeout applies when the session has neither data-plane activity nor control messages from the receiver for a bounded period (recommended: 5 minutes). The sender then cancels with `colink:transfer.peer_unreachable.v1`.
- Implementations SHOULD show the current state and route, and retry counts, to the user. The receiver shows the progress it measures; the sender shows the progress reported by [`file.v4.progress`](#filev4progress).

## Reasons

`reason` values use the [Reason Format](../README.md#reason-format). Unknown values are treated as `colink:transfer.generic.v1`.

| Reason | Used in | Meaning |
|--------|---------|---------|
| `colink:transfer.user_rejected.v1` | reject | The user declined |
| `colink:transfer.user_cancelled.v1` | cancel | The user cancelled |
| `colink:transfer.offer_expired.v1` | cancel | No decision within 60 seconds |
| `colink:transfer.storage_full.v1` | reject, result | Not enough storage |
| `colink:transfer.manifest_invalid.v1` | result | The manifest is invalid or does not match the summary |
| `colink:transfer.source_changed.v1` | result failures | The file changed or disappeared on the sender |
| `colink:transfer.checksum_mismatch.v1` | result failures | The checksum did not match after a retry |
| `colink:transfer.name_conflict.v1` | result failures | The name collides on the target file system |
| `colink:transfer.write_failed.v1` | result failures | The receiver could not write the entry |
| `colink:transfer.no_route.v1` | result | No route is available |
| `colink:transfer.route_failed.v1` | route-failed, result | A route failed; in a result, the recovery budget was exhausted |
| `colink:transfer.route_unsupported.v1` | route-failed | The route kind is not supported |
| `colink:transfer.peer_unreachable.v1` | cancel | Control delivery or the sender idle timeout failed |
| `colink:transfer.interrupted.v1` | local | The peer no longer knows the session |
| `colink:transfer.destination_exists.v1` | result | The authorized path of a filesystem upload already exists (see [`filesystem.md`](filesystem.md#fsv1upload)) |
| `colink:transfer.generic.v1` | any | Generic failure |

## Security

- **Trust.** Both control messages and data-plane authentication values may travel over Cloud Relay. The server can observe and modify relayed Business messages, so the protection of a session is as strong as the account-level trust in the relay, as in [Tunnels](../CoLinkServerRESTAPI/tunnel/README.md#security-model). This differs from `file.v3`, which sends `certFingerprint` and `transferToken` only over an AEAD-protected direct P2P connection.
- **Authentication.** The receiver authenticates the sender by pinning `certFingerprint`. The sender authenticates the receiver by `transferToken`, which is scoped to one session and is sent only inside TLS. Neither value is sent through a tunnel node in plaintext.
- **Network attackers.** On the LAN and through tunnel nodes, the data plane is protected by TLS. A device on the LAN that answers at the sender's address fails the pin check; the receiver treats this as a LAN route failure and selects a route again. A tunnel route is pinned in the same way.
- **Sender exposure.** The sender serves only manifest entries by index and does not follow links when opening files.
- **Receiver protection.** The receiver validates every path, writes only inside its staging directory, never creates links, enforces the manifest sizes and limits, and checks storage before accepting.
- **Logging.** Implementations MUST NOT log `transferToken`, and MUST keep the `Authorization` header out of logs.

## Filesystem Integration

`fs.v1.download` and `fs.v1.upload` select their file transfer version as described in [`filesystem.md`](filesystem.md#file-transfer-version-selection). A `file.v4` offer for an `fs.v1` operation declares exactly one top-level item. When the offer answers an `fs.v1` request, its envelope `correlationId` is the request's envelope `id`, and every retransmission of the offer carries the same `correlationId`.

## Version Compatibility

- `file.v4.*` requires Business Protocol Version 1.19.0 or later on both peers. A sender MUST check the receiver's advertised `businessVersion` before sending `file.v4.offer`.
- **Both peers ≥ 1.19.0:** the sender uses `file.v4` when a route is available, and otherwise falls back as described in [Version Selection](#version-selection).
- **Sender ≥ 1.19.0, receiver below 1.19.0:** the sender uses `file.v3` or `file.v2` for a single file. Several items or a directory cannot be transferred to such a receiver.
- **Sender below 1.19.0, receiver ≥ 1.19.0:** the sender uses `file.v3` or `file.v2`. The receiver MUST continue to support both for such senders.
- A device below 1.19.0 silently ignores `file.v4.*` messages, according to the standard forward-compatibility rule.
