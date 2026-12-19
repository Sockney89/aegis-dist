# Database interface

`stdlib/db/db.aegis` is a driver-injected database layer (Go-style). A driver
implements `DbDriver`; the `Db`/`Stmt`/`Rows` facade adds typed access, error
mapping and transactions, so application code depends only on the facade.

```aegis
let drv = SqliteDriver { }
let conn = drv.open(":memory:")
let db = Db { driver: &DbDriver(drv), conn: conn }

match db.query("SELECT name FROM items") {
    ok(rows) => {
        while rows.next() {
            println(rows.get_str(0))
        }
        rows.close()
    }
    err(m) => { println(m) }
}
```

## Facade

- `Db`: `exec(sql) -> Result[Int, Str]`, `prepare(sql) -> Result[Stmt, Str]`,
  `query(sql) -> Result[Rows, Str]`, `begin()/commit()/rollback()`,
  `errmsg() -> Str`, `close() -> Int`.
- `Stmt`: `bind_text/bind_int/bind_float(i, v) -> Int`,
  `step() -> Int` (1 row, 0 done, negative error), `next() -> Bool`,
  `get_str/get_int/get_float(i)`, `column_count()`, `column_name(i)`,
  `close() -> Int`.
- `Rows`: `next() -> Bool`, the typed getters, `columns() -> List[Str]`,
  `close() -> Int`.

Bind parameters are 1-based; column indexes are 0-based.

## Writing a driver

Implement `DbDriver`: `open`, `close`, `errmsg`, `exec`, `prepare`,
`bind_text/bind_int/bind_float`, `step`, `finalize`, `col_count`, `col_name`,
`col_str/col_int/col_float`. The driver contract:

- `open` and `prepare` return `null` on failure.
- `exec`, `bind_*`, `finalize` and `close` return `0` on success.
- `step` returns `1` for a row, `0` when done, negative on error.
- `errmsg` returns the connection's last error text.

`Conn` and `Stmt` are phantom handle tags: a C driver types its pointers as
`Handle[Conn]` / `Handle[Stmt]` (`Handle[Tag]` tags are never resolved or
converted, so any driver can use them for its own pointer types).

The driver value must outlive every `Db`, `Stmt` and `Rows` created from it: a
trait reference points at the driver's storage in the creating frame.

`stdlib/db/sqlite.aegis` is the reference implementation; see the
[SQLite driver](sqlite.md) page.
