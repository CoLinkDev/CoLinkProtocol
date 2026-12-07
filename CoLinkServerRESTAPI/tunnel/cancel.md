# Cancel Tunnel

Cancel a tunnel that has not paired. A device that abandons such a tunnel cancels it, so that it stops counting toward the account's concurrent-tunnel quota without waiting for its [acceptance deadline](node.md#acceptance-deadline).

## Endpoint

```
DELETE /api/v1/tunnels/{tunnelId}
```

## Request

Headers: `Authorization: Bearer <token>` and a [device request signature](../device-signature.md). The calling device is the one named by `CoLink-Device-Id`.

Path parameter `tunnelId`: the tunnel to cancel. The calling device MUST be one of the tunnel's two devices.

No request body or query parameters.

## Response

```json
{
  "code": 0,
  "data": null,
  "message": "ok"
}
```

## Behavior

- Either device of the tunnel can cancel it.
- The server checks the request in this order: authentication; the [device signature](../device-signature.md#verification) (`2020`, `2010`, `2022`, `2021`); the path (`4001`); the rate limits (`3001`); that the tunnel exists in the caller's account and the calling device is one of its two devices (`7004`); that the tunnel has not paired (`7009`).
- **A tunnel that has not paired and has not ended** is cancelled:
  - From the response on, the server issues no more tickets for it: [ticket requests](tickets.md) and allocation retries with its `requestId` fail with `7005`.
  - The node closes every connection of the tunnel with `4009` and rejects new connections with HTTP `409`. This takes effect at the node shortly after the response. If the two sides pair in the meantime, the node closes both connections with `4009`.
  - The tunnel stops counting toward the account's concurrent-tunnel quota once the node has closed it. If the node cannot be reached, the tunnel counts until its acceptance deadline.
- **A tunnel that has already ended without pairing** (cancelled, expired, or its node instance has ended): the request succeeds and changes nothing. Cancellation is therefore idempotent.
- **A tunnel that has paired**, whether it is still open or has ended: the request fails with `7009`. A paired tunnel is ended by closing its connections (see [Termination](node.md#termination)).

## Errors

| HTTP Status | Code | Condition |
|-------------|------|-----------|
| 400 | 2020 | The device signature headers are missing or malformed, the signature is invalid, or the nonce was already used. See [Device Request Signature](../device-signature.md). |
| 409 | 2021 | `CoLink-Key-Id` does not match the public key registered for the device. |
| 400 | 2022 | `CoLink-Timestamp` is outside the server's window. |
| 400 | 4001 | `tunnelId` is not a valid UUID. |
| 404 | 2010 | The calling device does not exist or does not belong to the authenticated account. |
| 404 | 7004 | The tunnel does not exist, belongs to another account, or does not list the calling device as one of its devices. |
| 409 | 7009 | The tunnel has paired and can no longer be cancelled. |
| 429 | 3001 | Rate limited. |

See [Error Codes](../error-codes.md) for authentication errors and the canonical code definitions.
