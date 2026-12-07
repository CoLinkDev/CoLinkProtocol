# Tunnel Node Protocol

Connection protocol between a device and a tunnel node. The node URL, including its path version (`/tunnel/v1`), is returned by [`POST /api/v1/tunnels`](allocate.md) and [`POST /api/v1/tunnels/{tunnelId}/tickets`](tickets.md). The `/api/v1/` tunnel endpoints return only node URLs that speak this version; see [Versioning](README.md#versioning).

## Connection

```
GET <nodeUrl>
Authorization: Bearer <ticket>
Upgrade: websocket
```

The ticket MUST be sent in the `Authorization` header, **not** in a URL query parameter, because URLs are routinely recorded in logs. See [Credentials](README.md#credentials).

### Rejection Before Upgrade

The node rejects a connection with a plain HTTP error and does not upgrade it to WebSocket:

| HTTP Status | Condition |
|-------------|-----------|
| 401 | The ticket is invalid, issued for another node or an earlier instance of this node, expired, already used, or presented after the tunnel's acceptance deadline. |
| 409 | The tunnel is **already paired**, or has ended (including by [cancellation](cancel.md)). |
| 503 | The node does not accept new tunnels (for example, it is shutting down). |

The node checks the ticket's signature, node, and instance first (`401`). If they are valid and the node knows that the tunnel is paired or has ended, it returns `409`. Otherwise, an expired, used, or late ticket gets `401`.

The client handles each status as described in [Client Behavior](README.md#client-behavior).

## Node Instances

Every ticket is bound to one **instance** of its node: a node that restarts becomes a new instance and loses all tunnel state.

- A node MUST reject, with HTTP `401`, every ticket issued for an earlier instance. Tunnels of the earlier instance have ended.
- The server MUST NOT issue tickets for an instance that it knows has ended. A ticket request for a tunnel whose node instance has ended returns `7006 tunnel node unavailable`.

## Pairing

### Acceptance Deadline

Every tunnel has one **acceptance deadline**, fixed at allocation and bound into every ticket for the tunnel. It is the tunnel's [ticket exchange deadline](README.md#concepts) plus the maximum ticket lifetime plus an allowance for clock skew between the server and the node, so it also covers a ticket issued just before the ticket exchange deadline.

- The node accepts a new connection for a tunnel only while the current time is **before** its acceptance deadline. A connection at or after the deadline is rejected with HTTP `401`.
- The node keeps the state of an ended tunnel, and the record of used tickets, at least until the acceptance deadline has been reached, so that a connection for an ended tunnel is rejected with HTTP `409` and can never start a new half of the tunnel.
- Servers and nodes keep their clocks synchronized. The clock-skew allowance is already part of the acceptance deadline; the node does not extend it.

### Waiting and Replacement

- The first side to arrive waits for the other. The waiting deadline of a connection that arrives at time `t` is the later of `t` plus the node's pairing timeout and the acceptance deadline. A peer that obtains its ticket before the ticket exchange deadline and connects immediately is therefore paired. A waiting deadline is never later than the acceptance deadline plus the pairing timeout.
- If the other side has not arrived by the deadline, the node closes the waiting connection with `4001` and the tunnel ends.
- **Before pairing**, if a new connection with a valid ticket arrives for a side that already has a connection, the new connection **replaces** the old one, and the old connection is closed with `4008`. This handles a client that reconnects before the node notices that its old connection is dead.
  - The node closes the old connection only **after** the new connection's WebSocket upgrade succeeds, so a failed upgrade never loses both connections.
  - On replacement, the waiting deadline is recalculated for the new connection with the same rule. Because new connections are accepted only until the acceptance deadline, replacement cannot extend the window indefinitely.
  - The replaced connection cannot tell whether the newer connection came from its own device (see [Client Behavior](README.md#client-behavior)).
- **After pairing**, any new connection for either side is rejected with HTTP `409`. Replacement is not allowed, because the byte stream has started and switching connections would corrupt it.

### Paired

- When both sides are connected, the node sends **one text frame** to each side:

  ```json
  {"type":"paired"}
  ```

- The node MUST enter the paired state before it sends `paired`, and MUST write `paired` to a connection before it writes any forwarded data to that connection. A side can therefore send as soon as it receives `paired`, even while the other side's `paired` is still in flight.

## Forwarding

- A client MUST NOT send any data frame, text or binary, before it receives `paired`; otherwise, the node closes the connection with `1008`.
- After `paired`, only binary frames are allowed. The node forwards their bytes unchanged. A text frame after pairing causes the node to close the connection with `1003`.
- **WebSocket message boundaries carry no meaning.** The node does not guarantee to preserve them. The business layer MUST treat the tunnel as one continuous byte stream.
- A single binary message, counting all of its fragments, MUST NOT exceed 1 MiB; otherwise, the node closes the connection with `1009`. A node that forwards a message before receiving all of it may already have forwarded part of it. Messages that the node sends also never exceed 1 MiB. Clients SHOULD use messages of at most 256 KiB; 64 KiB is RECOMMENDED.
- The node buffers at most a small, fixed amount of data per direction, independent of the amount transferred. When the receiving side stops reading and that buffer is full, the node stops reading from the sending side, and TCP backpressure propagates to the sender.
- The node sends WebSocket `Ping` frames periodically, and clients MUST respond with `Pong` (common libraries do this automatically).

## Termination

- A side closes the WebSocket with `1000` to end the tunnel normally. When to do so is defined by the business protocol that uses the tunnel. A `1000` close is a transport-level result only: whether the business session succeeded is decided by the business protocol.
- Before relaying a `1000` close, the node **MUST write all data already received in the same direction** to the other side, then close the other side with `1000`.
- When either side disconnects, the node closes the other side. The node records the first terminal cause of a tunnel atomically; that cause alone determines the close codes, even if other causes occur while the tunnel is closing. Close codes are relayed as follows:
  - A side closes with `1000`: the other side receives `1000`.
  - A close caused by **one side** (the violations `1003`, `1008`, `1009`; an abnormal disconnect; or a client close with a code other than `1000`, including a code in the `4000`–`4999` range): the causing side receives the corresponding code if its connection is still open, and the other side receives `4002`.
  - A **tunnel-level** limit enforced by the node (`4003` to `4007`), or a cancellation (`4009`): every open side receives the same code.
  - `4001` is sent only to the side that is waiting; `4008` is sent only to the replaced connection.
- The node never relays a client's close code or reason text to the other side. A client-chosen close code is returned only to that client, in the node's close reply; every other close that the node sends uses a code defined here, without reason text.

## Close Codes

| Code | Name | Description |
|------|------|-------------|
| 1000 | normal | The other side ended normally |
| 1003 | unsupported data | A text frame was sent after pairing |
| 1008 | policy violation | A data frame was sent before pairing |
| 1009 | message too big | A single message exceeded the limit |
| 4001 | pairing_timeout | The other side did not arrive within the pairing window; the tunnel has ended |
| 4002 | peer_closed | The other side disconnected abnormally or was closed for a reason caused by that side |
| 4003 | idle_timeout | No data flowed in either direction for too long |
| 4004 | max_duration | The tunnel exceeded its maximum lifetime |
| 4005 | byte_limit | The tunnel exceeded its byte limit |
| 4006 | node_draining | The node is shutting down and its grace period has ended |
| 4007 | stalled | One side did not read data for too long |
| 4008 | replaced | Before pairing, this connection was replaced by a newer connection for the same side, which did not necessarily come from this device |
| 4009 | cancelled | The tunnel was [cancelled](cancel.md) |

See [Client Behavior](README.md#client-behavior) for how clients handle each code.

Durations and byte limits are server configuration and are **not** defined by this protocol. Clients MUST NOT depend on specific values. Clients MUST treat an unrecognized close code in the `4000`–`4999` range as an abnormal close.
