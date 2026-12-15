# Channels

`Channel[T]` is a thread-safe FIFO queue for passing values between threads.
`recv()` **blocks** until a value is available or the channel is closed;
`try_recv` remains non-blocking. `cap > 0` bounds the channel: `send`
blocks while the queue is full (`cap: 0`, as in the examples, keeps it
unbounded).

```aegis
let mut ch = Channel[Int] { items: [], closed: [], head: [0], lock: <mutex>, cond: <cond>, cap: 0 }
ch.send(10)
ch.send(20)

match ch.try_recv() {
    some(n) => { println(str(n)) } // 10
    none => { println("empty") }
}

// blocking receive (waits until a value or close)
match ch.recv() {
    some(n) => { println(str(n)) } // 20
    none => { println("closed/empty") }
}

ch.close()
println(str(ch.is_closed())) // true
ch.free()
```

| Method | Returns | Behavior |
| --- | --- | --- |
| `send(value)` | `Empty` | Appends a value (blocks while full when `cap > 0`) and wakes waiters. |
| `try_recv()` | `Option[T]` | Removes and returns the oldest value, or `none`. Non-blocking. |
| `recv()` | `Option[T]` | Blocks until a value is available or the channel is closed. Returns `none` when closed and empty. |
| `close()` | `Empty` | Marks the channel closed and wakes all waiters. |
| `is_closed()` | `Bool` | Reports the closed flag. |
| `len()` | `Int` | Number of queued values. |
| `free()` | `Empty` | Releases the mutex and condition variable. |

`Channel[T]` is generic. Construct with all fields; `lock` and `cond` must be
fresh handles and `cap` is the maximum queue depth (`0` = unbounded). Use
`free()` when done to avoid leaking the handles. A bounded `send` that
blocks is released by a `recv`/`try_recv`/`close` on any thread.

The implementation uses a mutex + condition variable; `send`, `recv`,
`try_recv` and `close` all broadcast, because one condition variable
serves both the senders-wait-for-room and receivers-wait-for-item predicates
(signal-to-one could wake a waiter whose predicate is still false).
