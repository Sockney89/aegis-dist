# JSON

`stdlib/json.aegis` is a self-contained RFC 8259 JSON implementation written
in Aegis on top of compiler builtins (no C). It features a recursive-descent
parser with precise error messages, a compact serializer, and typed accessors
that return `Option`/`Result` instead of aborting.

A parsed document is a `Json` enum value:

```aegis
enum Json {
    Null,
    Bool(Bool),
    Num(Float),
    Int(Int),
    Str(String),
    Arr(List[Json]),
    Obj(Map[String, Json]),
}
```

`Null`, `Bool`, `Num`, `Int`, `Str` are scalars; `Arr`/`Obj` carry container
payloads. Integer literals parse to `Int` (full i64 precision); anything with a
fraction or exponent is a `Num` (f64). Both report `type_of` as `"num"`.
Because a container can hold enum values, a `List[Json]` or
`Map[String, Json]` can store *any* JSON value, including nested arrays and
objects.

## Parsing

`JsonParser` is stateless; construct one and call `parse`:

```aegis
let jp = JsonParser {}
match jp.parse(text) {
    ok(j)  => { /* use j */ }
    err(m) => { println(m) }
}
```

`parse` returns `Result[Json, Str]`. The parser:

- skips whitespace between tokens;
- decodes the literal escapes `\" \\ \/ \n \t \r` plus `\uXXXX` for those same
  code points (`\u0022 \u005c \u002f \u000a \u0009 \u000d`) and `\u0000`;
- rejects anything else: a `\uXXXX` for an unsupported code point, an unknown
  escape (`\b`, `\f` ...), a leading zero, a mangled number, a trailing
  non-whitespace character, or a structural mistake — each with a message that
  names the offending construct.

```aegis
let jp = JsonParser {}
let r = jp.parse("{\"a\":[1,2.5,null],\"b\":\"hi\\nthere\"}")
```

## Inspection

`type_of(j)` names the variant (`"null"`, `"bool"`, `"num"`, `"str"`, `"arr"`,
`"obj"`). The typed accessors return `Option` and yield `none` on a variant
mismatch instead of aborting:

| Method | Returns | Notes |
| --- | --- | --- |
| `is_null(j)` | `Bool` | true for `Json::Null` |
| `as_bool(j)` | `Option[Bool]` | |
| `as_float(j)` | `Option[Float]` | `Int` widens |
| `as_int(j)` | `Option[Int]` | `Int` exactly; whole `Num`s only (`f == f.floor()`) |
| `as_str(j)` | `Option[String]` | decoded string value |
| `as_arr(j)` | `Option[List[Json]]` | |
| `as_obj(j)` | `Option[Map[String, Json]]` | |
| `get(j, key)` | `Option[Json]` | `Obj` member by key (no abort on missing) |
| `at(j, i)` | `Option[Json]` | `Arr` element by index (bounds-checked) |

```aegis
match jp.as_int(item) {
    some(n) => { total = total + n }
    none    => { /* not a whole number */ }
}
let name = jp.get(person, "name")
```

## Serialization

`to_string(j)` produces compact JSON (`{"a":[1,2],"b":null}` — no whitespace).
`quote(s)` renders a `String` as a `"..."` literal with `\"`, `\\`, `\n`,
`\t`, `\r` escapes, so object keys and string values round-trip. `Num` values
are written with `str(f)`, `Int` values with `str(i)` (exact).

```aegis
let s = jp.to_string(doc)     // "{\"y\":true,\"z\":null,\"s\":\"hi\n\"}"
```

## Round-trip

The self-test suite exercises parse/stringify round-trips, error paths, and
container typed accessors. Because a `Map` iterates in hash order, only
*same-key-set* round-trips are asserted to be deterministic.

## Roadmap

The parser intentionally targets the RFC 8259 core. The roadmap calls for
indentation control in `to_string`, full `\uXXXX` code point decoding, and a
`parse_file` convenience over the IO stdlib. See [Roadmap](../roadmap.md).

## Unicode and NUL boundary

The parser accepts `\u0000` in strings, but a NUL byte is not safe across the
C ABI used by the runtime and by SQLite/FFI bindings: it terminates C strings
and can truncate reads/writes. Validate or strip NUL (`\u0000`) before passing
parsed JSON to any C-backed API, and prefer keeping JSON payloads inside the
Aegis `String` type.
## Building JSON

Construct values with the enum variants directly, then serialize with
`JsonParser.to_string`:

```aegis
let mut m: Map[Str, Json] = {}
m.insert("name", Json::Str("alice"))
m.insert("age", Json::Num(30.0))
let j = Json::Obj(m)
let s = JsonParser {}.to_string(j)   // {"name":"alice","age":30}
```

Arrays: Json::Arr(xs) where xs: List[Json]. Use Json::Null, Json::Bool(b), Json::Num(f), Json::Int(i), Json::Str(s).

## Data binding

`JsonCodec` is the per-type binding trait:

```aegis
trait JsonCodec {
    fn to_json(self) -> Json
    fn from_json(self, j: Json) -> Result[Self, Str]
}

struct User { id: Int, name: Str }

impl JsonCodec for User {
    fn to_json(self) -> Json {
        return Json::Obj({ "id": Json::Int(self.id), "name": Json::Str(self.name) })
    }
    fn from_json(self, j: Json) -> Result[User, Str] {
        let jp = JsonParser { }
        return ok(User { id: jp.req_int(j, "id")?, name: jp.req_str(j, "name")? })
    }
}
```

The field helpers report the field and the actual type instead of aborting:

| Helper | Returns | Error text |
| --- | --- | --- |
| `req_str(j, key)` | `Result[Str, Str]` | `missing field 'x'` / `field 'x': expected Str, got num` |
| `req_int` / `req_float` / `req_bool` | `Result[T, Str]` | same shape |
| `req_arr` / `req_obj` | `Result[..., Str]` | same shape |
| `opt_str(j, key)` | `Str` | `""` when absent or not a string |

`tests/e2e/bind_suite.aegis` is the worked example (round-trip plus error cases).


## New in 0.1.4

- to_string_pretty(j) - indented JSON.
- parse_lines(text) / encode_lines(items) - JSON Lines.
- pointer(j, path) - JSON Pointer (RFC 6901) lookup.
