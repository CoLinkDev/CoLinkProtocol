# Obtain Tunnel Ticket

Obtain a ticket that lets the calling device connect to the tunnel node as its own side of the tunnel. The peer uses this endpoint after it receives the tunnel ID from the requester; the requester uses it to reconnect before pairing.

## Endpoint

```
POST /api/v1/tunnels/{tunnelId}/tickets
```

## Request

Headers: `Authorization: Bearer <token>` and a [device request signature](../device-signature.md). The calling device is the one named by `CoLink-Device-Id`.

Path parameter `tunnelId`: the tunnel ID, as received from the requester in a business control message or from the caller's own allocation response.

No request body.

## Response

```json
{
  "code": 0,
  "data": {
    "tunnelId": "a1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e",
    "nodeUrl": "wss://node.example/tunnel/v1",
    "ticket": "<opaque>",
    "ticketExpiresInMs": 30000,
    "exchangeExpiresInMs": 75000
  },
  "message": "ok"
}
```

| Field | Type | Description |
|-------|------|-------------|
| tunnelId | string | Tunnel identifier |
| nodeUrl | string | WSS URL of the assigned tunnel node. Connect only to this URL. |
| ticket | string | Opaque, single-use ticket for the caller's own side. Send it only to `nodeUrl`. See [Credentials](README.md#credentials). |
| ticketExpiresInMs | number | Milliseconds until the ticket expires. The client MUST connect immediately. See [Deadlines](README.md#deadlines). |
| exchangeExpiresInMs | number | Milliseconds until the tunnel's [ticket exchange deadline](README.md#concepts). See [Deadlines](README.md#deadlines). |

The response carries only what the caller needs to connect. Business context, such as the business session that the tunnel serves, comes from the business protocol's control messages.

## Behavior

- **Both devices of the tunnel** can request tickets, each for its **own** side. The requester uses this to reconnect before pairing without allocating a new tunnel.
- Tickets can be requested repeatedly before the ticket exchange deadline. Each ticket can be used only once.
- The server checks the request in this order: authentication; the [device signature](../device-signature.md#verification) (`2020`, `2010`, `2022`, `2021`); the path (`4001`); the rate limits (`3001`); that the tunnel exists in the caller's account and the calling device is one of its two devices (`7004`); the ticket exchange deadline and cancellation (`7005`); the tunnel's node instance (`7006`). A tunnel of another account and a tunnel that does not list the caller both return `7004`, so the response does not reveal whether such a tunnel exists.
- Ticket requests are rate limited per device and per tunnel, so that a device cannot issue tickets without bound or keep replacing connections.

## Errors

| HTTP Status | Code | Condition |
|-------------|------|-----------|
| 400 | 2020 | The device signature headers are missing or malformed, the signature is invalid, or the nonce was already used. See [Device Request Signature](../device-signature.md). |
| 409 | 2021 | `CoLink-Key-Id` does not match the public key registered for the device. |
| 400 | 2022 | `CoLink-Timestamp` is outside the server's window. |
| 400 | 4001 | `tunnelId` is not a valid UUID. |
| 404 | 2010 | The calling device does not exist or does not belong to the authenticated account. |
| 404 | 7004 | The tunnel does not exist, belongs to another account, or does not list the calling device as one of its devices. |
| 410 | 7005 | The ticket exchange deadline has passed, or the tunnel was [cancelled](cancel.md). A new tunnel is needed. |
| 503 | 7006 | The tunnel's node instance is no longer available (for example, the node restarted or was removed). A new tunnel is needed. |
| 429 | 3001 | Rate limited. |

See [Error Codes](../error-codes.md) for authentication errors and the canonical code definitions.
