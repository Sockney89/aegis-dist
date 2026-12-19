# WebSocket

WebSocket client and framing helpers built on `stdlib/net.aegis`. Server-side
upgrade helpers live in `http.aegis` (`ws_is_upgrade`, `ws_accept`,
`ws_upgrade_response`); this page covers the client side and rich receive.

```aegis
let ws = Ws {}
let conn = ws.connect("127.0.0.1", 8080, "/")
if conn == null { /* handshake failed */ }
ws.send_text(conn, "hello")
let reply = ws.recv_text(conn, 4096)
ws.close(conn, 1000)
```

| Method | Returns | Notes |
| --- | --- | --- |
| `connect(host, port, path)` | `Handle[TcpConn]` | client handshake; `null` on failure |
| `connect_tls(host, port, path, server_name, ca_path)` | `Handle[TcpConn]` | TLS WebSocket |
| `send_text(conn, text)` | `Int` | masked client frame |
| `send_binary(conn, data)` | `Int` | masked client frame |
| `recv_text(conn, max)` | `Str` | text payload; `""` on close |
| `recv_binary(conn, max)` | `Str` | binary payload |
| `recv_frame(conn, max)` | `WsFrame` | payload + opcode + close_code |
| `ping(conn, text)` | `Int` | send ping |
| `pong(conn, text)` | `Int` | send pong |
| `close(conn, code)` | `Int` | send close frame |
| `close_code(conn)` | `Int` | last received close code |

`WsFrame` has fields `payload: Str`, `opcode: Int` (0=text, 1=binary, 2=close,
3=ping, 4=pong), `close_code: Int`.

Client frames are masked automatically (RFC 6455). The runtime auto-responds to
incoming pings with pongs during `recv_text`/`recv_frame`. Payload lengths use
the full 64-bit extended form on both send and receive, continuation frames are
reassembled into one message, and the mask direction is enforced (clients mask,
servers do not).

## SSE helpers

`Http.sse_headers()` returns a `Map[Str, Str]` with the SSE response headers,
and `Http.sse_event(event, data)` / `Http.sse_format(event, data)` format a
single event. `Http.sse_headers` sets `Content-Type: text/event-stream`,
`Cache-Control: no-cache`, `Connection: keep-alive`.
