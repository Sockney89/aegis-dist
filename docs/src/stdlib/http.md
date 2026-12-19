# HTTP

A minimal HTTP/1.1 server built on `stdlib/net.aegis`. `serve` starts a
**supervised service**: the parent owns the listener, worker processes accept
and dispatch each connection to a `fn(Request) -> Response` handler, and a
crashed worker is restarted with backoff (exponential restart cap) while the
other workers keep serving. `serve_inline` runs the single-process accept loop
instead, and `serve_on` / `serve_one` stay inline for deterministic tests and
embedding.

```aegis
let http = Http {}
fn handler(self) -> fn(Request) -> Response {
    return |req: Request| -> Response {
        let h = Http {}
        if req.path == "/" {
            return h.respond_ok("webapp ok")
        }
        return h.respond_404()
    }
}
let rc = http.serve(8080, handler())   // supervised by default
```

| Type | Fields |
| --- | --- |
| `Request` | `method: Str`, `path: Str`, `params: Map[Str, Str]`, `headers: Map[Str, Str]`, `body: Str`, `query: Map[Str, Str]`, `version: Str` |
| `Response` | `status: Int`, `headers: Map[Str, Str]`, `body: Str` |

| Method | Returns | Notes |
| --- | --- | --- |
| `respond_ok(body)` | `Response` | status 200, empty headers |
| `respond_404()` | `Response` | status 404, `"not found"` |
| `respond_400()` | `Response` | status 400, `"bad request"` |
| `with_header(r, name, value)` | `Response` | copy `r` with one more header |
| `respond_json(body)` | `Response` | status 200 with `Content-Type: application/json; charset=utf-8` |
| `json_escape(s)` | `Str` | escape a string for safe inclusion in a JSON string literal |
| `serve_on(net, listener, handler)` | `Int` | answer exactly one connection on a pre-bound listener, then release it |
| `serve_on_max(net, listener, handler, max)` | `Int` | `serve_on` with a request size cap in bytes |
| `respond_status(code, body)` | `Response` | arbitrary status code |
| `redirect(code, location)` | `Response` | status + `Location` header |
| `with_cookie(r, name, value)` | `Response` | sets `Set-Cookie: name=value` |
| `serve(port, handler)` | `Int` | listen on `127.0.0.1` and run a supervised multi-process service (workers restart on fault) |
| `serve_inline(port, handler)` | `Int` | single-process accept loop (old `serve` behavior) |
| `Service.start(port, workers)` | `Int` | runtime supervisor entry: `0` parent, `1` worker, `2` inline fallback, `<0` bind failure |
| `Service.port()` | `Int` | actual bound port (useful with port `0`) |
| `Service.is_child()` | `Bool` | true in a re-exec'd worker (Windows), for skipping parent-only init |
| `serve_on_tls(net, listener, handler)` | `Int` | TLS variant of `serve_on` (TLS is transparent to the handler) |
| `serve_tls(port, cert_path, key_path, handler)` | `Int` | TLS server; POSIX takes a PEM chain + PEM key, Windows a PKCS#12 (`.pfx`) bundle |

`serve_on` splits out the bind so the caller can pick an ephemeral port, read it
back with `net.port(l)`, and publish it before blocking in `accept`. A router
can be built by matching on `req.method` and `req.path` in the handler.

## Response headers

`response_text` serializes the custom `headers` map first (hash-bucket order),
then emits `Content-Type: text/plain; charset=utf-8` only when no
`content-type` key is present (matched case-insensitively), and finally forces
`Content-Length` (computed from the body) and `Connection: close`. Header names
keep their case; lookups on `Request.headers` are case-sensitive, and a
duplicate request header collapses to the last value. Custom
`Content-Length`/`Connection` entries cannot be overridden.

## Request parsing and connections

`parse_request` splits the request at the header terminator, parses the header
lines into `Request.headers` (a `Map[Str, Str]`), records the request line's
`method`, `path` (query included - use `strip_query`) and `version`, and decodes
a chunked body.

Requests are framed exactly: one ends at `header_end + Content-Length` (or at
the end of the chunked body), and bytes after it stay buffered for the next
request. **Pipelining works**, and a body never contains the next request.
`max` caps the whole request (64 KiB by default; `read_request_max` /
`serve_on_max` for more); the header section has its own 16 KiB cap and is
answered with 431.

Connection behavior follows HTTP/1.1: HTTP/1.1 keeps the connection open unless
`Connection: close`; HTTP/1.0 closes unless `Connection: keep-alive`. Any
400/413/431/505 response closes the connection. Conflicting framing is rejected
with 400 (`Transfer-Encoding` together with `Content-Length`, disagreeing
duplicate `Content-Length` values, a non-numeric length); only
`Transfer-Encoding: chunked` is accepted. `HEAD` responses carry the headers
(including `Content-Length`) but no body, and `204`/`304` responses carry no
body.

A malformed request line is reported as a `Request` whose `method` is `""`
(check with `is_valid`) - v1 cannot carry a struct inside `Option[...]`, so the
empty sentinel is the error channel rather than `none`.

## Forms, middleware, static files and streaming

**Multipart forms.** `parse_multipart(req)` decodes a `multipart/form-data`
body into `List[Part]`, where `Part { name: Str, filename: Str, data: Str }`
holds the field name, the optional file name and the raw bytes. `boundary_of`
extracts the boundary from a `Content-Type` value, and `header_param` reads a
`key="value"` parameter from a part header.

```aegis
let http = Http {}
let parts = http.parse_multipart(req)
loop p in parts {
    println(p.name + " = " + p.data)
}
```

**Middleware.** `Server { handler, pre, post }` composes a handler:
`pre` functions transform the `Request` in order, `post` functions transform the
`Response` in reverse order (onion model), and `compose()` returns a plain
`fn(Request) -> Response` for `serve_on`/`serve`.

```aegis
let srv = Server {
    handler: handler(),
    pre: [|req: Request| -> Request { return req }],
    post: [|req: Request, resp: Response| -> Response { return resp }]
}
let composed = srv.compose()
```

**Static files.** `static_dir(url_path, root)` maps a URL path under a root
directory (`"/"` -> `index.html`), rejects `..`/backslash traversal and missing
files with 404, and sets the MIME type from the extension. `static_handler(root)`
wraps it as a handler; `static_file(path)` serves one file.

**Streaming responses.** `serve_stream_on(net, listener, handler)` calls
`handler(req, stream)` where `Stream` writes the response incrementally:
`begin(code, headers)` sends the status line and headers with
`Transfer-Encoding: chunked`, `write_chunk(text)` / `sse(event, data)` append
chunks, and `end()` sends the terminator.

```aegis
fn handler(self) -> fn(Request, Stream) -> Empty {
    return |req: Request, st: Stream| -> Empty {
        let mut hs: Map[Str, Str] = {}
        hs.insert("Content-Type", "text/event-stream")
        let b = st.begin(200, hs)
        let w = st.sse("tick", "1")
        let e = st.end()
        return
    }
}
```

## TLS clients

`client_request_tls` (plus `client_get_tls` / `client_post_tls`) mirror the
plain-HTTP helpers but dial with `net.connect_tls`. The `server_name` argument
is put in SNI and checked against the peer certificate; `ca_path` is a PEM
bundle of trusted roots (`""` means the system trust store). A failed
handshake or verification returns a `Response` with status `0` and the reason
in `body`.

```aegis
let http = Http {}
let r = http.client_get_tls("127.0.0.1", port, "localhost", "ca.pem", "/hello")
```

## Stateful handlers, path patterns and serving notes

A handler is a closure, so state that must survive between requests lives in a
captured container rather than a scalar local:

```aegis
let mut counts: Map[Str, Int] = {}
let handler = |req: Request| -> Response {
    let c = counts.get_or(req.path, 0) + 1
    counts.insert(req.path, c)
    return Http {}.respond_ok(str(c))
}
```

Since 0.1.0, closures may capture named structs and enum constructors in
addition to scalars, strings, handles and containers, so a parsed `JsonParser`
or a `Json::Num`/`Json::Str` variant can be referenced inside a handler without
instantiating it on every request. Capturing `self` (the method receiver) is
still rejected.

Route patterns such as `"/contacts/{id}"` contain literal braces, but Aegis
interpolates `{...}` inside string literals, so escape them: `"/contacts/\{id\}"`.
`path_matches` and `match_path` (and `HttpRouter`) work on the escaped form.

`serve` is supervised (process workers, restart on fault); `serve_inline` and
`serve_on`/`serve_one` handle one connection to completion before the next
`accept` and suit a minimal API or a smoke test. `serve_threaded` keeps a
worker thread per connection for shared in-memory state. Supervised workers are
isolated processes, so handler state is not shared between them: keep
supervised handlers stateless or persist state externally. POSIX workers are
forked (memory snapshot at fork); on Windows workers re-exec the executable, so
application init before `serve` runs again in each worker (`Service.isChild()`
lets code skip parent-only init). Supervision requires a single-threaded build
(`--threads 1`); threaded builds fall back to the inline loop.

A supervised worker can retire itself to bound long-running memory: set
`AEGIS_WORKER_RECYCLE_REQUESTS` to a positive count and a worker exits after
that many connections, after which the supervisor restarts it exactly like a
faulted worker. This is opt-in because in-worker actor state is lost on
retirement; keep supervised handlers stateless or persist state externally.

## Client helpers

In addition to `client_request`/`client_get`/`client_post` and their `_tls`
variants, the module ships a URL parser and convenience wrappers:

| Method | Returns | Notes |
| --- | --- | --- |
| `parse_url(url)` | `Url` | parse `http://`/`https://` URLs; defaults port 80/443 and path `/` |
| `client_get_url(url)` | `Response` | GET against a full URL string |
| `client_post_url(url, body)` | `Response` | POST against a full URL string |

`Url` has fields `host: Str`, `port: Int`, `path: Str`, `tls: Bool`.

## WebSocket upgrade

`ws_is_upgrade`, `ws_accept` and `ws_upgrade_response` implement the HTTP
upgrade handshake; `ws_send`/`ws_recv` wrap the runtime's framed text helpers:

| Method | Returns | Notes |
| --- | --- | --- |
| `ws_is_upgrade(req)` | `Bool` | whether `req` is a WebSocket upgrade request |
| `ws_accept(req)` | `Str` | `Sec-WebSocket-Accept` value for the request key |
| `ws_upgrade_response(req)` | `Response` | 101 Switching Protocols response |
| `ws_send(conn, text)` | `Int` | send a text frame |
| `ws_recv(conn, max)` | `Str` | receive a text frame (up to `max` bytes) |
| `ws_ping(conn, text)` | `Int` | send a ping frame |
| `ws_pong(conn, text)` | `Int` | send a pong frame |
| `ws_close(conn, code)` | `Int` | send a close frame |

## Constraints

Single-threaded: one connection is handled to completion before the next
`accept`. `serve` binds `127.0.0.1` (use `net.listen` + `serve_on` for other
bind addresses). Since 0.1.0 the seed modules are auto-loaded by the compiler
prelude, so `Http` and `Net` are available without listing files; use
`--no-prelude` to disable or `--stdlib DIR` to override.

## Threaded serving (MT8)

`serve_threaded(port, handler)` accepts connections in the main thread and
handles each on a worker thread (via `thread_spawn`), so requests no longer
serialize behind a single `accept` loop. Each connection keeps its own
keep-alive loop. Mutable globals are rejected under `--threads`, so shared
state must use `SharedList`/`SharedMap` or actor state.


## New in 0.1.4

- Http.mime_type(path) - extension to MIME type.
- Http.static_file now sets Content-Type.
- Http.static_file rejects paths containing `..` (returns 404).
- Http.ws_send_binary(conn, data) - binary WebSocket frames.
## Client maturity (cookies, redirects, multipart, chunked, timeouts, proxy)

### Cookies

`parse_set_cookie` / `parse_set_cookies` extract a `Map[Str, Str]` from a
response's `Set-Cookie` header (attributes after `;` are ignored). `cookie_header`
joins a jar into a `Cookie:` header value. `client_request_cookies` sends that
header. Cookies are managed explicitly (no hidden jar state):

```aegis
let r1 = http.client_request("GET", host, port, "/cookie", "")
let jar = http.parse_set_cookies(r1)
let r2 = http.client_request_cookies("GET", host, port, "/cookie", "", jar)
```

### Redirects

`client_follow(method, host, port, path, body, max)` follows up to `max`
redirects with proper method/body rules: 301/302/303 switch to GET and drop the
body; 307/308 preserve method and body. Relative `Location` values are resolved
against the current URL. `client_get_follow`, `client_get_follow_n`,
`client_follow_url` and `client_request_follow_url` are convenience wrappers.

### Multipart form-data

```aegis
let mut fields: Map[Str, Str] = {}
fields.insert("name", "alice")
let body = http.multipart_body(fields)          // body text
let ct   = http.multipart_content_type()       // Content-Type header value
```

Text fields only in v1 (binary file parts need byte arrays, see W6).

### Chunked transfer encoding

`encode_chunked(data)` wraps a body in chunked TE; `decode_chunked(raw)`
decodes a chunked response. `read_request` auto-detects
`Transfer-Encoding: chunked` and `exchange` decodes chunked responses, so
`client_request` returns the decoded body.

### Timeouts and retries

- `client_request_timeout(method, host, port, path, body, timeout_ms)` sets
  recv/send timeouts before the exchange.
- `client_request_retry(method, host, port, path, body, attempts, delay_ms)`
  retries on connect failure or empty response, sleeping `delay_ms` between
  attempts.

### Proxy

`client_request_proxy(method, host, port, path, body, proxy_host, proxy_port)`
sends an absolute URI to an HTTP proxy. HTTPS via CONNECT tunnel is deferred.

### New helpers

| Method | Returns | Notes |
| --- | --- | --- |
| `parse_set_cookie(value)` | `Map[Str, Str]` | parse one `Set-Cookie` value |
| `parse_set_cookies(resp)` | `Map[Str, Str]` | from a response |
| `cookie_header(jar)` | `Str` | join jar into a `Cookie:` value |
| `client_request_cookies(..., jar)` | `Response` | send a cookie jar |
| `client_request_timeout(..., timeout_ms)` | `Response` | recv/send timeout |
| `client_request_retry(..., attempts, delay_ms)` | `Response` | retry on failure |
| `client_request_proxy(..., proxy_host, proxy_port)` | `Response` | HTTP proxy |
| `client_follow(method, host, port, path, body, max)` | `Response` | redirect-following request |
| `client_get_follow_n(host, port, path, max)` | `Response` | GET with redirect limit |
| `client_follow_url(url, max)` | `Response` | GET URL with redirects |
| `client_request_follow_url(method, url, body, max)` | `Response` | any method, URL, redirects |
| `multipart_boundary()` | `Str` | fixed boundary |
| `multipart_body(fields)` | `Str` | multipart/form-data body |
| `multipart_content_type()` | `Str` | matching Content-Type |
| `encode_chunked(data)` | `Str` | chunked TE encoder |
| `decode_chunked(raw)` | `Str` | chunked TE decoder |
| `to_hex(n)` | `Str` | lowercase hex |
| `serve_one(net, listener, handler)` | `Int` | handle one connection, keep listener open |
