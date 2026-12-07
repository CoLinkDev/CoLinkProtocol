# Device Request Signature

A device request signature proves that an HTTP request comes from a specific device of the account, not only from a holder of the account's access token. The device signs the request with the Ed25519 private key of its identity; the server verifies it with the public key registered for that device (see [Register Device](devices/register.md)).

An endpoint requires a device signature only when its document says so. Such an endpoint takes the calling device only from the `CoLink-Device-Id` header and has no `deviceId` field in its body or query.

## Headers

A signed request carries the account's access token as usual (`Authorization: Bearer <token>`) and these headers:

| Header | Value |
|--------|-------|
| `CoLink-Device-Id` | The calling device's ID: a UUID v4 in lowercase canonical form (8-4-4-4-12 hexadecimal digits with hyphens). |
| `CoLink-Timestamp` | The time of signing in Unix milliseconds, as a decimal integer without sign, leading zeros, or fraction. |
| `CoLink-Nonce` | 16 bytes from a CSPRNG, encoded as base64url without padding (22 characters). A new nonce is generated for every request, including every retry. |
| `CoLink-Key-Id` | The fingerprint of the public key that the device signs with: `sha256:` followed by the lowercase hexadecimal SHA-256 of the 32-byte raw Ed25519 public key. |
| `CoLink-Signature` | The 64-byte Ed25519 signature over the [signing input](#signing-input), encoded as base64url without padding (86 characters). |

Each header appears exactly once. Header names are case-insensitive, as in HTTP; header values are case-sensitive and MUST match the formats above exactly.

## Signing Input

The signing input is the UTF-8 encoding of the following lines, joined with a single line feed (`0x0A`), with no line feed after the last line:

```
colink-device-request-v1
<method>
<target>
<accountId>
<deviceId>
<timestamp>
<nonce>
<keyId>
<bodyHash>
```

| Line | Value |
|------|-------|
| `colink-device-request-v1` | Fixed domain separation string |
| `<method>` | The HTTP method in uppercase, for example `POST` |
| `<target>` | The API path: the part of the request path that starts with `/api/`, exactly as sent (including its percent-encoding), followed by `?` and the raw query string exactly as sent when the request has a query. Nothing is decoded, re-encoded, or reordered. |
| `<accountId>` | The account's user ID as returned by [login](auth/login.md) (`userId`), in lowercase canonical form |
| `<deviceId>` | The value of `CoLink-Device-Id` |
| `<timestamp>` | The value of `CoLink-Timestamp` |
| `<nonce>` | The value of `CoLink-Nonce` |
| `<keyId>` | The value of `CoLink-Key-Id` |
| `<bodyHash>` | The lowercase hexadecimal SHA-256 of the exact bytes of the request body. A request without a body uses the SHA-256 of the empty string (`e3b0c442…b855`, 64 hexadecimal digits). |

Example of a signing input (illustrative values only):

```
colink-device-request-v1
POST
/api/v1/tunnels/a1c2d3e4-f5a6-4b7c-8d9e-0f1a2b3c4d5e/tickets
550e8400-e29b-41d4-a716-446655440000
770e8400-e29b-41d4-a716-446655440002
1764563400123
q2t1Zk9xS0d6bE1wN3J3dQ
sha256:3b4c…
e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855
```

Rules for clients:

- Signed requests MUST NOT use `Content-Encoding`. The body hash covers the bytes as sent.
- The client signs with its current identity key. After a [key rotation](devices/rotate-key.md), it signs with the new key only after the server has confirmed the rotation.
- Every request, including a retry of an earlier request (for example, an allocation retried with the same `requestId`), gets a new timestamp, a new nonce, and a new signature.
- A reverse proxy in front of the server MUST forward the request body and the path from `/api/` onward unchanged, and MUST forward the `CoLink-*` headers.

## Verification

The server verifies a signed request after it has authenticated the access token, and before any endpoint-specific check, in this order:

1. **Headers.** All five headers are present exactly once and match their formats. Otherwise: `2020`.
2. **Device.** `CoLink-Device-Id` names a device of the authenticated account. Otherwise: `2010`.
3. **Time.** `CoLink-Timestamp` is within 300 seconds of the server's current time, in either direction. Otherwise: `2022`.
4. **Key.** `CoLink-Key-Id` is the fingerprint of the public key currently registered for the device. Otherwise: `2021`.
5. **Signature.** The signature verifies over the signing input with that public key, using strict Ed25519 verification as in RFC 8032 (non-canonical encodings of `S` are rejected). Otherwise: `2020`.
6. **Nonce.** The pair (`CoLink-Device-Id`, `CoLink-Nonce`) has not been accepted before. The server records the pair atomically when it accepts the request, and remembers it for at least 600 seconds; across server instances, a pair is accepted at most once. Otherwise: `2020`.

The server records a nonce only for a request that passed steps 1–5, so invalid requests cannot fill the nonce store. A request that fails verification has no other effect.

## Client Handling of Errors

| Code | Meaning | Client action |
|------|---------|---------------|
| `2020` | The headers, signature, or nonce are invalid | A client error. Do not retry the same request unchanged. |
| `2021` | The server has a different public key for this device | Synchronize the device's public key with the server (see [Device Identity & Trust](../ImplementGuide/0-device-identity-and-trust.md)), then retry with a new signature. |
| `2022` | The timestamp is outside the server's window | The device clock differs from the server's. The client MAY compute a clock offset from `serverTimeMs` and retry once with a corrected timestamp. |

A `2022` error response carries the server's time in `data`, as an exception to the common error envelope:

```json
{
  "code": 2022,
  "data": { "serverTimeMs": 1764563400123 },
  "message": "request timestamp out of range"
}
```

| Field | Type | Description |
|-------|------|-------------|
| serverTimeMs | number | The server's time when it generated the response, in Unix milliseconds |

A client that corrects its timestamps keeps the offset (`serverTimeMs` minus its own time when the response arrived) and applies it to later signed requests. It MUST NOT change the device's system clock. `serverTimeMs` is used only to correct signing timestamps, never to evaluate deadlines.

## Security Properties

- A holder of the access token alone cannot act as a device: it also needs that device's private key.
- A captured request cannot be replayed: its nonce is accepted once, and its timestamp expires after 300 seconds.
- The signature covers the method, the API path and query, the account, the device, and the body, so a captured signature cannot be moved to another request.
- **Limit.** While the registered public key of a device can be replaced with the access token alone (see [Register Device](devices/register.md) and [Rotate Device Key](devices/rotate-key.md)), a holder of the token can register a key of its own for a device and then sign as that device. The signature raises the bar and makes such a takeover visible, because the real device's requests then fail with `2021`. It is not yet a complete defense.

## Endpoints

| Endpoint | Document |
|----------|----------|
| `GET /api/v1/tunnels/availability` | [Tunnel availability](tunnel/availability.md) |
| `POST /api/v1/tunnels` | [Allocate tunnel](tunnel/allocate.md) |
| `POST /api/v1/tunnels/{tunnelId}/tickets` | [Obtain tunnel ticket](tunnel/tickets.md) |
| `DELETE /api/v1/tunnels/{tunnelId}` | [Cancel tunnel](tunnel/cancel.md) |
