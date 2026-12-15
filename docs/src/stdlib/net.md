# Net

Minimal blocking TCP for backend servers, over the runtime's socket helpers
(Windows Winsock / POSIX). Connections and listeners are
opaque `Handle[T]` values; user code only ever passes them back to the `Net`
methods.

Aegis has no free functions, so TCP hangs off one instance:

```aegis
let net = Net {}
if net.init() != 0 {
    println("winsock init failed")
}
let l = net.listen("127.0.0.1", 8080)
if l == null { /* bind/listen failed */ }
let conn = net.accept(l)   // blocking accept
```

| Method | Returns | Notes |
| --- | --- | --- |
| `init()` | `Int` | WSACleanup-safe WSAStartup once; 0 on success. Call before any other method. |
| `listen(host, port)` | `Handle[TcpListener]` | bind + listen; `null` on failure; empty host binds `INADDR_ANY` |
| `port(listener)` | `Int` | the actual bound port (needed after port 0) |
| `accept(listener)` | `Handle[TcpConn]` | blocking; `null` when the listener died |
| `connect(host, port)` | `Handle[TcpConn]` | dial out; `null` on failure |
| `recv(conn, max)` | `Str` | up to `max` bytes; `""` means EOF or error |
| `send(conn, data)` | `Int` | bytes written; short count or `-1` means the peer went away |
| `close_conn(conn)` | | release a connection handle |
| `close_listener(listener)` | | release a listener handle |

## Hostnames and DNS

`host` is either a numeric IPv4 or a hostname. Resolution inside the runtime
tries `inet_pton` first (no resolver round trip for `127.0.0.1`) and falls back
to `getaddrinfo(AF_INET, SOCK_STREAM)`, so `net.connect("api.example.com", 80)`
works like `net.connect("127.0.0.1", 80)`. IPv6 is not handled yet; the
resolver asks for `AF_INET` only.

## Port 0

`listen(host, 0)` asks the OS for an ephemeral port; read it back with
`port(listener)` before blocking in `accept`. This is what makes a one-process
smoke test deterministic: the caller can print the real port for a client to
dial.

## Blocking and ownership

Everything is synchronous - one connection at a time, no threads. Handles are
opaque: they must not be stored in containers crossing the FFI boundary, and are
closed explicitly. `recv` returning `""` is the caller's stop signal (EOF and
error share the channel). ## TLS / HTTPS

A TLS connection is still a socket underneath, so `recv`, `send`,
`close_conn`, `poll` and `peer_name` route through the session unchanged:
every helper written against plain TCP (including `http.aegis`) works over TLS
without modification.

```aegis
let net = Net {}
if net.init() != 0 { /* ... */ }
if !net.tls_available() {
    println("TLS unavailable: " + net.tls_last_error())
}
let l = net.listen_tls("127.0.0.1", 0, "server.pem", "server-key.pem")
let port = net.port(l)
let conn = net.connect_tls("127.0.0.1", port, "localhost", "ca.pem")
println("negotiated: " + net.tls_version(conn))
```

| Method | Returns | Notes |
| --- | --- | --- |
| `tls_available()` | `Bool` | `true` when a backend is usable (SChannel on Windows; OpenSSL 1.1/3.x on POSIX) |
| `tls_last_error()` | `Str` | last TLS error message, empty when nothing failed |
| `tls_version(conn)` | `Str` | `"TLSv1.2"` etc. for a live connection |
| `connect_tls(host, port, server_name, ca_path)` | `Handle[TcpConn]` | verified client; `""` `ca_path` uses the system trust store; `null` on failure |
| `connect_tls_insecure(host, port, server_name)` | `Handle[TcpConn]` | no certificate or hostname verification (tests only) |
| `listen_tls(host, port, cert_path, key_path)` | `Handle[TcpListener]` | TLS listener; accepted connections are handshaken before `accept` returns |

Notes:

- `server_name` drives SNI and hostname verification, so it may differ from
  the dial address (`connect_tls("127.0.0.1", port, "localhost", ca)`).
- On POSIX the backend is `libssl`/`libcrypto` 1.1 or 3.x, loaded with
  `dlopen` on first use: a plain-TCP program never gains a link-time `libssl`
  dependency. TLS 1.2 is the floor (`SSL_CTX_ctrl(..., 123, 0x0303)`).
- On Windows the backend is SChannel + Crypt32; the server certificate must
  be a PKCS#12 bundle (`.pfx`) and `key_path` is ignored.
- `ca_path == ""` means system roots. A separate `connect_tls_insecure` exists
  for tests and local pinning; do not use it in production code.
- A wrong root or hostname mismatch makes `connect_tls` return `null` and
  stores the reason in `tls_last_error()`.
- TLS renegotiation initiated by the peer is attempted via SChannel's
  ApplyControlToken/InitializeSecurityContext handshake; on failure the read
  returns an error and tls_last_error() reports the reason.

## UDP

Connectionless datagrams use a separate `Handle[UdpSocket]`:

```aegis
let net = Net {}
if net.init() != 0 { /* ... */ }
let s = net.udp_socket()
net.udp_bind(s, "127.0.0.1", 0)
net.udp_sendto(s, "ping", "127.0.0.1", 9000)
let pkt = net.udp_recvfrom(s, 1024)   // UdpPacket { data, host, port }
net.udp_close(s)
```

| Method | Returns | Notes |
| --- | --- | --- |
| `udp_socket()` | `Handle[UdpSocket]` | create a datagram socket |
| `udp_bind(sock, host, port)` | `Int` | bind to a local address/port; `0` on success |
| `udp_sendto(sock, data, host, port)` | `Int` | bytes sent; `-1` on error |
| `udp_recvfrom(sock, max)` | `UdpPacket` | datagram up to `max` bytes plus sender address |
| `udp_set_nonblocking(sock, mode)` | `Int` | toggle non-blocking mode |
| `udp_set_timeout(sock, recv_ms, send_ms)` | `Int` | set receive/send timeouts in milliseconds |
| `udp_poll(sock, events, timeout_ms)` | `Int` | poll for readability/writability |
| `udp_close(sock)` | | release the socket handle |

`UdpPacket` has fields `data: Str`, `host: Str`, `port: Int`. Polling uses the
same event bitmask as TCP (`1` = readable, `2` = writable).
## Async I/O (reactor)

Aegis has no `async`/`await`. Concurrency is the actor/event model, and I/O
integrates into the same runtime event loop through a **main-thread reactor**:
a socket is *watched* for readiness, and a retained closure runs when it becomes
ready. The closure captures whatever state it needs (including `Net` and the
handle) and may `emit` events into the actor loop.

```aegis
let net = Net {}
net.init()
let l = net.listen("127.0.0.1", 0)
net.listener_set_nonblocking(l, true)
let port = net.port(l)

net.watch_listener(l, 1, | | {
    let c = net.accept(l)
    if c != null {
        net.set_nonblocking(c, true)
        let raw = net.recv(c, 4096)
        net.send(c, "HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nok")
        net.close_conn(c)
    }
    net.unwatch_listener(l)
    println("async io OK")
})
```

| Method | Returns | Notes |
| --- | --- | --- |
| `watch_conn(conn, events, handler)` | `Int` | register a connection; 0 on success |
| `unwatch_conn(conn)` | | remove interest |
| `watch_listener(l, events, handler)` | `Int` | register a listener |
| `unwatch_listener(l)` | | remove interest |
| `watch_udp(sock, events, handler)` | `Int` | register a UDP socket |
| `unwatch_udp(sock)` | | remove interest |

`events` uses the same bitmask as `poll`: `1` = readable, `2` = writable,
`4` = error/hup. `io_watch` / `io_unwatch` are the underlying builtins and
accept any handle kind.

### Contract and pitfalls

- **Callbacks must be non-blocking.** A blocking `recv`/`accept` stalls the
  whole reactor. Put the socket in non-blocking mode (`set_nonblocking`) and
  drain in a loop until `recv` returns `""`.
- **Level-triggered readiness.** A ready socket stays ready until drained, so a
  writable socket whose buffer always has space will re-fire every iteration.
  Watch for writability only while there is pending output, and unwatch once
  drained.
- **Callbacks are not event handlers.** They run on the main thread with no
  current event, so `event_arg` / `event_id` are not meaningful; capture
  needed data through the closure.
- **Exit semantics.** The program (and the event loop) exits only when the
  watch set is empty **and** there are no queued events, timers, or in-flight
  handlers. A long-lived server therefore runs until the process is killed;
  one-shot tests must call the matching `unwatch_*`. Forgetting to unwatch is
  the most common cause of a hang.
- **Env lifetime.** The closure environment is retained on watch and released
  on unwatch or on socket close, so captures (including containers) stay alive
  for the lifetime of the watch.
- **TLS.** Watched TLS connections poll through the same readiness path; the
  TLS pending-data case is handled inside `poll`.

## IPv6

TCP listeners and connections now accept IPv6 hosts (`"::1"`, `"::"`, or any
IPv6 literal). Numeric IPv6 addresses are detected via `inet_pton`; hostnames
are resolved with `getaddrinfo` over both `AF_INET` and `AF_INET6`.

```aegis
let l = net.listen("::1", 0)
let port = net.port(l)
let conn = net.connect("::1", port)
```

`net.listen("::", 0)` binds a dual-stack listener on platforms that allow it.

## DNS resolution

`net.dns_resolve(host)` returns the first resolved address as a string
(IPv4 preferred, then IPv6). Numeric addresses pass through unchanged.

```aegis
let ip = net.dns_resolve("localhost")   // "127.0.0.1" or "::1"
```

Asynchronous resolution can be done with `thread_spawn` wrapping
`dns_resolve` for non-blocking use with the reactor.

## Connect timeout

`net.connect_timeout(host, port, timeout_ms)` dials with a bounded timeout
instead of the OS default.

## Connection pooling

A `Pool` reuses idle connections per host/port with an idle timeout:

```aegis
let pool = Pool {}
let p = pool.new(4, 5000)          // max 4 idle, 5s idle timeout
let c = pool.acquire(p, host, port)
net.send(c, "GET / HTTP/1.1\r\n\r\n")
let resp = net.recv(c, 4096)
pool.release_host(p, c, host, port)  // return to pool
println("idle=" + str(pool.size(p)))
pool.close(p)
```

`release` (without host) stores the connection without host metadata (less
useful for reuse); prefer `release_host`. Expired idle connections are closed
automatically on acquire.

