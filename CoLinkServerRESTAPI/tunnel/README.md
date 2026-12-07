# Tunnels

A tunnel is a server-provided **byte stream** between two devices of the same account. Each device opens a WSS connection to a tunnel node assigned by the server; the node pairs the two connections and forwards bytes between them unchanged.

Tunnels let a business protocol carry bulk traffic outside the Cloud WebSocket, which remains the control plane. A tunnel is infrastructure: the business protocol decides when to use one, coordinates it through its control messages, and handles every failure. Each business protocol opts in explicitly; relay data modes defined by existing Business Protocol documents remain valid.

## Documents

| Document | Description |
|----------|-------------|
| [`availability.md`](availability.md) | `GET /api/v1/tunnels/availability`: discover whether tunnels can currently be used |
| [`allocate.md`](allocate.md) | `POST /api/v1/tunnels`: allocate a tunnel and obtain the caller's ticket |
| [`tickets.md`](tickets.md) | `POST /api/v1/tunnels/{tunnelId}/tickets`: obtain a ticket for a device of the tunnel |
| [`cancel.md`](cancel.md) | `DELETE /api/v1/tunnels/{tunnelId}`: cancel a tunnel that has not paired |
| [`node.md`](node.md) | Tunnel node connection protocol: connection, pairing, forwarding, termination, and close codes |

## Versioning

- The REST endpoints follow the REST path version (`/api/v1/`). See [HTTP API Versioning](../README.md#http-api-versioning).
- The node connection protocol uses its own path version (`/tunnel/v1`), carried in the `nodeUrl` returned by the server. The `/api/v1/` tunnel endpoints MUST return only node URLs that speak `/tunnel/v1`. A later node protocol version will be offered only to clients that declare support for it.
- The [end-to-end protection](#end-to-end-protection) inside a tunnel and the protocol it carries are defined and versioned by the business protocol. The tunnel node does not take part in them.
- Tunnels do not add or change any Cloud WebSocket message and are **not** governed by the Cloud WebSocket Protocol Version or `wsVersion`.

## Concepts

| Term | Meaning |
|------|---------|
| Requester | The device that calls `POST /api/v1/tunnels`. |
| Peer | The other device named in the allocation request. |
| Tunnel ID | The UUID that identifies a tunnel. The requester passes it to the peer in a business control message. It is an identifier, **not** a credential. |
| Ticket | An opaque, short-lived, single-use string that authorizes one WSS connection to the tunnel node. See [Credentials](#credentials). |
| Ticket exchange deadline | The time, on the server's clock, until which the server issues tickets for a tunnel. It is fixed at allocation. Responses report it as `exchangeExpiresInMs` (see [Deadlines](#deadlines)). |
| Tunnel node | A server-operated endpoint that pairs the two connections and forwards bytes. |

### Sides

A tunnel has two sides: the **requester** and the **peer**. Each side is one device, fixed at allocation. Once paired, the tunnel treats both sides alike; what each side does inside the byte stream (for example, which one is the TLS client) is defined by the business protocol.

## Flow

```mermaid
sequenceDiagram
    participant A as Device A (requester)
    participant S as Server
    participant N as Tunnel node
    participant B as Device B (peer)

    A->>S: POST /api/v1/tunnels
    S-->>A: tunnelId + ticket(A) + nodeUrl
    A->>N: WSS (ticket A), waits
    A->>B: Business control message carrying tunnelId
    B->>S: POST /api/v1/tunnels/{tunnelId}/tickets
    S-->>B: ticket(B) + nodeUrl + tunnel context
    B->>N: WSS (ticket B)
    N-->>A: paired
    N-->>B: paired
    A->>B: (over the tunnel) end-to-end protected session, defined by the business protocol
    A->>B: (inside it) business data
```

## Security Model

- **The tunnel node is not trusted with business data.** It can read and modify the bytes it forwards, so business data travels only inside [end-to-end protection](#end-to-end-protection) between the two devices, authenticated with values from the business protocol's control messages. The node and the network see only ciphertext. The protection is as strong as the route that carries those control messages; over Cloud relay, this is the same account-level trust as for the relay itself.
- **Tunnel requests are signed by the device.** Every tunnel endpoint requires a [device request signature](../device-signature.md), so the access token alone does not let its holder act as another device of the account. While a device's registered public key can still be replaced with the access token alone, a holder of the token can register a key of its own for a device, sign as that device, and obtain tickets for a tunnel whose ID it learns, for example to disrupt it before pairing (close code `4008`); see the [limit](../device-signature.md#security-properties) of device signatures. A holder that can also send and receive the account's relayed control messages can take part in the end-to-end authentication, and is within the account-level trust described above.

### Credentials

The ticket is the only credential in the tunnel protocol:

- The server MUST issue tickets so that they cannot be forged or guessed.
- A ticket MUST be bound to its tunnel, node instance, holder device and that device's side, the tunnel's acceptance deadline, and its own expiry. A node MUST reject a ticket issued for another node or for an earlier instance of itself (see [Node Instances](node.md#node-instances)).
- A node MUST enforce single use atomically: of concurrent connections presenting one ticket, at most one is accepted.
- A ticket is sent only to its `nodeUrl`. It MUST NOT be disclosed to the peer device or any other party, and clients MUST NOT parse it.
- Servers and nodes MUST NOT log ticket values, and deployments MUST keep the node's `Authorization` header out of proxy logs and error reports. Clients MUST NOT write tickets to logs, crash reports, telemetry, or persistent storage.
- Tunnel IDs MUST be UUID v4 values generated with a CSPRNG. They are not secret and may be logged.

### End-to-End Protection

The tunnel node is not trusted, so all business data in a tunnel MUST be encrypted and authenticated end to end between the two devices:

- Each side authenticates the other with values delivered in the business protocol's control messages, never through the tunnel itself.
- Secret authentication values MUST be scoped to one business session.

The business protocol defines the security protocol (for example, TLS 1.3), how each side is authenticated, and the protocol carried inside it.

## Rules for Business Protocols

Every business protocol that uses tunnels MUST define:

1. **End-to-end protection.** How the data in the tunnel is [protected end to end](#end-to-end-protection), how each side is authenticated, and the protocol carried inside.
2. **Delivery.** Which device requests the tunnel, what each side does inside the byte stream, and the control message that delivers the `tunnelId` to the peer. That message MUST NOT carry a ticket: each device obtains its own ticket from the server. The peer can obtain a ticket only before the tunnel's ticket exchange deadline, which the requester learns as `exchangeExpiresInMs`, so the business protocol MUST plan the delivery, including its retransmissions, within that deadline, and MUST define what the requester does when the deadline passes before the tunnel is paired (typically, it abandons the tunnel and allocates a new one).
3. **Use of tunnels.** How business sessions map to tunnels, and when a tunnel is abandoned. Every tunnel is used once: it carries one byte stream, it cannot be rejoined after pairing, and continuing after it ends requires a new tunnel.
4. **Failure handling.** What happens when tunnels are unsupported or unavailable, when allocation fails with `7007` (the account's quota is temporarily exhausted), or when any step fails: allocation or ticket request, pairing, the end-to-end protection, or the transfer. The outcome can be a retry, another transport, another protocol version, or ending the session with a clear error. The business protocol also defines the control messages by which a side reports a failed tunnel; these messages carry the `tunnelId`.

## Deadlines

Client and server clocks can differ by many seconds, and a device's wall clock can be changed or adjusted at any time. The tunnel endpoints therefore report the deadlines that a client acts on, the ticket expiry and the ticket exchange deadline, as **durations**, never as timestamps:

- `ticketExpiresInMs` and `exchangeExpiresInMs` are non-negative integers: the milliseconds from the moment the server generates the response until the deadline, rounded down.
- The client computes the local deadline as the reading of a monotonic clock taken when it receives the response, plus the duration. It MUST NOT convert the duration into a wall-clock time, and MUST NOT compare any server-provided time with its own wall clock.
- Rounding down makes the local deadline slightly early. The time the response spends in transit makes it late by at most that transit time; a client MAY subtract a small safety margin to cover it.
- The same deadline reported in several responses (for example, after an allocation retry, or in a ticket response) has a smaller duration in each later response.

## Client Behavior

- Clients MUST connect only to the `nodeUrl` returned by the server, and MUST NOT construct or guess node addresses.
- Handle node close codes (see [Close Codes](node.md#close-codes)) as follows:

| Close | Handling |
|-------|----------|
| `1000` | The other side ended the tunnel normally. Whether the business session succeeded is decided by the business protocol. |
| `4008` | The connection was replaced before pairing. If this device reconnected and its newer connection's WebSocket upgrade succeeded, ignore the code. Otherwise, treat it as below. |
| `4009` | The tunnel was cancelled. If this device cancelled it, no further handling is needed. Otherwise, treat it as below. |
| Any other code | The tunnel has ended, and a new tunnel is needed. |

- Handle an HTTP rejection of a node connection (see [Rejection Before Upgrade](node.md#rejection-before-upgrade)) as follows. If another connection of this device for the tunnel is still open, ignore the failed attempt. Otherwise:

| Status | Handling |
|--------|----------|
| `401` | If this device has not received `paired`, it MAY request a new ticket and reconnect, a bounded number of times. Otherwise, a new tunnel is needed. |
| `409`, `503` | A new tunnel is needed. |

- A ticket request that fails with `7005` or `7006` also means that a new tunnel is needed. When a new tunnel is needed, this is a terminal event for the tunnel: the requester allocates a new tunnel or ends the session, and the peer reports the failure (rule 4).
- If an allocation request gets no response, the requester MAY retry it with the same `requestId` (see [Idempotency](allocate.md#idempotency)).
- **Before pairing**, a device whose connection fails MAY request a new ticket and reconnect; the new connection replaces the old one. Reconnecting is optional: a device that does not reconnect handles the failure as needing a new tunnel. **After pairing**, a tunnel cannot be rejoined.
- The pairing window is server configuration, and clients MUST NOT depend on its length. The requester MAY close its waiting connection earlier when a business timeout expires.
- A device that abandons a tunnel before it is paired SHOULD [cancel](cancel.md) it, so that it stops counting toward the account's concurrent-tunnel quota. An abandoned tunnel that is not cancelled keeps counting until its [acceptance deadline](node.md#acceptance-deadline). Retries SHOULD be bounded and backed off.
- A `7007` response to an allocation request is temporary: the account's quota is exhausted for now. It does not mean that tunnels are unavailable.
- A `404` or `405` without a CoLink envelope from a tunnel endpoint means that the server does not support tunnels. See [Detecting Unsupported Capabilities](../README.md#detecting-unsupported-capabilities).

## Compatibility

| Combination | Behavior |
|-------------|----------|
| Older client + newer server | Unaffected. Older clients never call tunnel endpoints. |
| Newer client + older server | The availability endpoint returns `404` without a CoLink envelope. The client treats tunnels as unsupported and follows the business protocol's behavior for unavailable tunnels. |
| Newer client + newer server, tunnels disabled | The availability endpoint returns `available: false`. Handled as above. |

## Limits

Tunnel durations, idle timeouts, byte limits, and quotas are server configuration and are **not** part of the protocol. Clients MUST NOT depend on specific values.

## Module Error Codes

See [Error Codes](../error-codes.md#tunnel-7xxx).
