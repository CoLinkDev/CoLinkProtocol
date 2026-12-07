# Tunnel Availability

Discover whether tunnels are currently enabled and served by a tunnel node.

A business protocol often has to choose its transport **before** it starts a session, while the tunnel itself is allocated later. This endpoint lets it make that choice up front instead of restarting the session after a failed allocation.

## Endpoint

```
GET /api/v1/tunnels/availability
```

## Request

Headers: `Authorization: Bearer <token>` and a [device request signature](../device-signature.md). The calling device is the one named by `CoLink-Device-Id`.

No request body or query parameters.

## Response

```json
{
  "code": 0,
  "data": {
    "available": true
  },
  "message": "ok"
}
```

```json
{
  "code": 0,
  "data": {
    "available": false
  },
  "message": "ok"
}
```

| Field | Type | Description |
|-------|------|-------------|
| available | boolean | Whether tunnels are enabled and a healthy tunnel node exists |

The response carries `Cache-Control: no-store`, so that an HTTP cache never serves a stale result or another account's result.

## Interpreting the Result

| Result | Meaning |
|--------|---------|
| `available: true` | The server supports tunnels, the feature is enabled, and a healthy tunnel node exists. The account's quota is not considered: a temporarily exhausted quota is reported by the allocation request (`7007`). |
| `available: false` | The server supports tunnels, but they are currently unavailable: the feature is disabled, or no healthy tunnel node exists. |
| HTTP `404` or `405` without a CoLink envelope | The server does not support tunnels (an older server). Treat tunnels as unavailable; a later query can find that the server has been upgraded. See [Detecting Unsupported Capabilities](../README.md#detecting-unsupported-capabilities). |
| Network error, timeout, `5xx`, or any other response that is not a CoLink envelope | **Temporarily unknown.** Treat tunnels as temporarily unavailable. Clients MUST NOT mark the server as permanently unsupported because of these failures. |

The result is advisory. Even when it reports `available: true`, a later allocation can still fail (for example, with `7001 tunnel unavailable` or `7007 tunnel quota exceeded`), and the client MUST handle that failure as defined by the business protocol.

## When to Query

A client queries availability each time a feature needs to choose its transport, for example before it offers a business session that would use a tunnel. A client MAY reuse a result for a short time, but MUST NOT cache it beyond that, so that a server upgrade or a change in the feature's state is picked up. A result belongs to the account that obtained it, and a client MUST NOT use it after logout, an account switch, or a loss of authentication.

## Errors

| HTTP Status | Code | Condition |
|-------------|------|-----------|
| 400 | 2020 | The device signature headers are missing or malformed, the signature is invalid, or the nonce was already used. See [Device Request Signature](../device-signature.md). |
| 409 | 2021 | `CoLink-Key-Id` does not match the public key registered for the device. |
| 400 | 2022 | `CoLink-Timestamp` is outside the server's window. |
| 404 | 2010 | The calling device does not exist or does not belong to the authenticated account. |

See [Error Codes](../error-codes.md) for authentication errors and the canonical code definitions.
