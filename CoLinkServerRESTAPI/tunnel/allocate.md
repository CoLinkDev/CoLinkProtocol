# Allocate Tunnel

Allocate a tunnel between the calling device and another device of the same account. The response carries the tunnel ID, which the caller passes to the peer, and the caller's own ticket.

## Endpoint

```
POST /api/v1/tunnels
```

## Request

Headers: `Authorization: Bearer <token>` and a [device request signature](../device-signature.md). The calling device is the one named by `CoLink-Device-Id`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| peerDeviceId | string | yes | Peer device UUID. It MUST belong to the same account and MUST differ from the calling device. |
| requestId | string | yes | UUID chosen by the caller for this allocation attempt. A retry of the same attempt reuses it. See [Idempotency](#idempotency). |

```json
{
  "peerDeviceId": "770e8400-e29b-41d4-a716-446655440002",
  "requestId": "0b7d9c3e-2a41-4f6e-8c5d-7e9f1a2b3c4d"
}
```

The calling device becomes the tunnel's requester, and `peerDeviceId` names its peer (see [Sides](README.md#sides)). The server does **not** require the peer to be online.

## Response

```json
{
  "code": 0,
  "data": {
    "tunnelId": "a1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
    "nodeUrl": "wss://node.example/tunnel/v1",
    "ticket": "<opaque>",
    "ticketExpiresInMs": 30000,
    "exchangeExpiresInMs": 120000
  },
  "message": "ok"
}
```

| Field | Type | Description |
|-------|------|-------------|
| tunnelId | string | Tunnel identifier. Pass it to the peer in a business control message. |
| nodeUrl | string | WSS URL of the assigned tunnel node. Connect only to this URL. |
| ticket | string | Opaque, single-use ticket for the caller's own connection. Send it only to `nodeUrl`. See [Credentials](README.md#credentials). |
| ticketExpiresInMs | number | Milliseconds until the ticket expires. See [Deadlines](README.md#deadlines). |
| exchangeExpiresInMs | number | Milliseconds until the tunnel's [ticket exchange deadline](README.md#concepts): the server issues tickets for this tunnel only before it. See [Deadlines](README.md#deadlines). |

## Behavior

- The ticket is short-lived. The client MUST connect to the node **immediately** after receiving it. See [`node.md`](node.md).
- The peer MUST obtain its ticket before the ticket exchange deadline; a peer that does so and connects immediately is paired (see [Pairing](node.md#pairing)). The deadline is enforced on the server's clock, without clock-skew tolerance.
- The server stores the tunnel with its account, node instance, requester and peer devices, and ticket exchange deadline. These values decide every later ticket request.
- Allocation is subject to account-level quotas (such as concurrent tunnels) and a per-device allocation rate limit. The values are server configuration.

## Idempotency

Idempotency prevents a lost response from leaving an unknown tunnel that counts toward the account's quota.

- The server remembers each `requestId` per account for as long as the tunnel it allocated can exist: at least until its ticket exchange deadline and until the tunnel has ended. A delayed duplicate request therefore never creates a second tunnel while the first one may still be running.
- A request with a remembered `requestId`, from the same calling device and with the same `peerDeviceId`, does not allocate another tunnel. The server returns the same `tunnelId` and `nodeUrl` with a newly issued ticket for the caller. `ticketExpiresInMs` and `exchangeExpiresInMs` are computed at the time of this response; the deadline itself does not change, so `exchangeExpiresInMs` is smaller than in the first response.
- A request with a remembered `requestId` from a different calling device or with a different `peerDeviceId` fails with `7008`.
- A matching retry fails with `7005` after the ticket exchange deadline or after the tunnel was [cancelled](cancel.md), and with `7006` if the tunnel's node instance is no longer available. Only after the first tunnel can no longer exist may the server forget the `requestId`; a later request with it then allocates a new tunnel.
- A retry is subject to the allocation rate limit like any other request and can fail with `3001`; the client then backs off before retrying.
- A client retries only when it did not receive a response, a bounded number of times shortly afterwards, and uses a new `requestId` for every new allocation attempt. After `7005` or `7006`, the client continues as for a new allocation attempt.

## Errors

| HTTP Status | Code | Condition |
|-------------|------|-----------|
| 400 | 2020 | The device signature headers are missing or malformed, the signature is invalid, or the nonce was already used. See [Device Request Signature](../device-signature.md). |
| 409 | 2021 | `CoLink-Key-Id` does not match the public key registered for the device. |
| 400 | 2022 | `CoLink-Timestamp` is outside the server's window. |
| 400 | 4001 | A field is missing, or `peerDeviceId` or `requestId` is not a valid UUID. |
| 404 | 2010 | The calling device or `peerDeviceId` does not exist or does not belong to the authenticated account. |
| 400 | 7003 | `peerDeviceId` equals the calling device. |
| 503 | 7001 | Tunnels are disabled or no tunnel node is available. |
| 429 | 7007 | The account's tunnel quota is exceeded. This is temporary; see [Client Behavior](README.md#client-behavior). |
| 409 | 7008 | `requestId` was already used for an allocation with different fields. |
| 410 | 7005 | A retry with a remembered `requestId` arrived after the tunnel's ticket exchange deadline, or after the tunnel was cancelled. |
| 503 | 7006 | A retry with a remembered `requestId` refers to a tunnel whose node instance is no longer available. |
| 429 | 3001 | The device exceeded the allocation rate limit. |

See [Error Codes](../error-codes.md) for authentication errors and the canonical code definitions.
