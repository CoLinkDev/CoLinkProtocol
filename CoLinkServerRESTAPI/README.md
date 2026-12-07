# Server Protocol

## Modules

| Module | Description |
|--------|-------------|
| [`auth`](auth/) | Account authentication and session management |
| [`devices`](devices/) | Account device registration and management |
| [`notes`](notes/) | Account-scoped Markdown notes, tags, attachments, and offline synchronization |
| [`push`](push/) | HTTP push notification delivery |
| [`tunnel`](tunnel/) | Tunnel allocation, the tunnel node protocol, and end-to-end protection rules for bulk device-to-device byte streams |
| [`update`](update/) | Application update metadata and downloads |
| [`websocket`](websocket/) | Cloud WebSocket tickets, presence, relay, and server-originated events |

## HTTP APIs Common Conventions

- Prefixed with `/api`
- Authentication via `Authorization: Bearer <token>` header. Endpoints that say so also require a [device request signature](device-signature.md).
- Authenticated endpoints MUST reject an otherwise valid access token when its account is disabled, using `1030 unauthorized`.
- HTTP REST JSON timestamps: ISO 8601 UTC strings in RFC 3339 format (for example, `2026-09-12T05:00:00Z`)
- Cloud WebSocket envelope timestamps: Unix milliseconds, as defined by the Cloud WebSocket protocol
- IDs: UUID v4
- Response envelope: `{ "code": 0, "data": {...}, "message": "ok" }`
- Error envelope: `{ "code": <errorCode>, "data": null, "message": "description" }`. `data` is `null` unless the definition of the error code specifies its content (for example, [`2022`](device-signature.md#client-handling-of-errors)).

Response body of `/api/push` uses the Bark-compatible format documented in [`push/README.md`](push/README.md) instead of the common response envelope.

Successful attachment content downloads from `GET /api/v1/note-attachments/:attachmentId/content` return the raw binary response defined in [`notes/attachments/download.md`](notes/attachments/download.md), while their errors continue to use the common error envelope.

### HTTP API Versioning

- The major version of an HTTP API is expressed by its path prefix (for example, `/api/v1/` and `/api/v2/`).
- Within one path version, only additive changes are allowed: new endpoints, new optional request fields, new response fields, and new error codes. Clients MUST ignore unrecognized response fields, and servers MUST ignore unrecognized request fields.
- Because an older server ignores a field it does not recognize, a new optional request field is additive only if ignoring it has the same effect as omitting it, and the client does not rely on the server honoring it for correctness or security. A field that a client relies on (for example, one that requests stricter validation or deduplication) requires a new endpoint, a new path version, or a capability the client discovers first.
- A new error code MUST NOT make a request fail that previously succeeded under the same conditions. Clients MUST handle an unrecognized error code according to its HTTP status.
- Changes to the semantics, required status, HTTP status, or error-code meaning of an existing endpoint MUST NOT be made within the same path version. Such changes require a new path version or a new endpoint.

#### Detecting Unsupported Capabilities

A **CoLink envelope** is a JSON object body with an integer `code`, a string `message`, and a `data` member, as defined in the common conventions above. An error envelope with an unrecognized code is still a CoLink envelope.

- A server MUST NOT answer a route it does not implement with HTTP `404` or `405` carrying a CoLink envelope. A server MAY authenticate a request before routing it, so an unimplemented route can still receive an authentication error.
- When a client calls a newer endpoint and receives HTTP `404` or `405` **whose body is not a CoLink envelope** (for example, an empty body), the capability is not available through the server the client is talking to. The client degrades as defined by that capability's documentation.
- A `404` that carries a CoLink envelope (for example, `2010 device not found` or `6001 note not found`) is a business error. The endpoint exists, and the client MUST NOT conclude that the capability is unsupported.
- `401` and `403` responses are authentication or authorization errors and MUST NOT be interpreted as missing capabilities.
- Any other response that is not a CoLink envelope (for example, an HTML page with status `200` returned by a misconfigured proxy or web fallback, or a `5xx` from a gateway) does not show whether the capability exists. The client treats the capability as temporarily unavailable and checks again later.
- A reverse proxy in front of the server MUST forward `/api/` requests that it does not recognize to the server and MUST pass the server's `404` and `405` responses through with their bodies unchanged. Otherwise clients cannot distinguish business errors from unsupported capabilities.
- An unsupported result is not permanent. Clients re-check it at the times defined by the capability, so a server upgrade is picked up later. The same rule covers a server rollback: if the server is downgraded to a version without the capability, a client that still has a cached "supported" result degrades correctly once it receives a `404` or `405` without an envelope.

### Error Codes

See [`error-codes.md`](error-codes.md) for the complete error code registry, including range allocation, global codes, and all module-specific codes.
