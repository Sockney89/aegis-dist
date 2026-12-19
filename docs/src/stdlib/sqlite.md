# SQLite driver

`stdlib/db/sqlite.aegis` implements `DbDriver` for SQLite. It is opt-in:
it lives outside the prelude (so a plain build never needs SQLite), needs
`stdlib/db/db.aegis` for the traits, and needs the SQLite library (or its
amalgamation) at link time.

```powershell
aegis app.aegis stdlib\db\db.aegis stdlib\db\sqlite.aegis vendor\sqlite3.c `
      --emit-exe app.exe --main App::main
```

```aegis
let drv = SqliteDriver { }
let conn = drv.open("app.db")
if conn == null {
    println("could not open the database")
    return 1
}
let db = Db { driver: &DbDriver(drv), conn: conn }

match db.exec("CREATE TABLE IF NOT EXISTS items(name TEXT)") {
    ok(n) => { }
    err(m) => { println(m) }
}
db.close()
```

Text parameters are bound with a NULL destructor (`SQLITE_STATIC`): Aegis
strings are never freed, so the buffer outlives the statement. Column text is
snapshotted into an Aegis string, so it stays valid after the next `step`.

See `tests/e2e/sqlite_driver_suite.aegis` for a complete example (open, DDL,
bound inserts, row reads, column metadata, rollback/commit, error path).
