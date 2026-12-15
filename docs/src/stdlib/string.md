# String operations

`String` (spelled `Str` in type annotations) is an ARC-copied immutable
string. `+` concatenates; `==` / `!=` compare by content. Individual
characters are reached with a `loop c in s` iteration, which binds `c` to a
single-character `Str` (see [control flow](../language/control-flow.md)).

## Raw strings

A raw string literal uses backticks instead of quotes and does **not**
interpolate `{...}`: braces are literal, which is convenient for JSON, regexes,
and path templates:

```aegis
let json = `{"name": "alice", "age": 30}`
println(json)                       // {"name": "alice", "age": 30}
let pat  = `path is /a/{id}`       // no escaping needed
```

The only escape in a raw string is a backslash-backtick for a literal backtick.
Raw strings are a `Str` like any other and support all `String` methods.

## Interpolation `{expr}` holes that are evaluated and stringified
at run time:

```aegis
let n = 42
let msg = "score: {n} of {n + 1}"   // "score: 42 of 43"
let who = "world"
println("hello {who}")              // "hello world"
```

Only str()-able scalar holes are allowed — `Int`, `Float`, `Bool`, and
`String`. Containers are rejected with
`interpolated values must be str()-able scalars or String, got List(Int)`.
Literal braces are written `\{` and `\}` (an unescaped `{` always starts a
hole). Interpolation is preserved by the formatter (`--fmt`).

### Format specifiers

A hole may carry a format specifier after a `:`:

```
{expr:[[fill]align][width][.precision][type]}
```

- `align`: `<` (left), `>` (right), `^` (center). Numbers default right,
  strings left.
- `fill`: a single character before the align mark (e.g. `0>8`); a `0`-prefixed
  width (`05`) is zero-padding shorthand for right-aligned numbers.
- `width`: minimum field width in characters.
- `.precision`: decimal places for a Float (`f`), or significant digits for `g`.
- `type`: `f` fixed-point Float (`%f`), `d` decimal Int, `s` String, `g` the
  general `str(Float)` form (the default).

```aegis
let x = 3.14159
let i = 42
"{x:.2f}"      // "3.14"
"{x:>10.2f}"   // "      3.14"
"{i:05d}"      // "00042"
"{i:>6}"       // "    42"
```

The type must match the value: `"{i:.2f}"` on an `Int` is a semantic error
(`format spec type 'f' requires a Float, got Int`). The spec is preserved by the
formatter (`--fmt`).
For fixed-decimal or padded output outside interpolation, `Float.format(digits)`
and `Int.pad(width)` are compiler builtins:

## Compiler builtins

| Method | Returns | Notes |
| --- | --- | --- |
| `length()` | `Int` | byte length |
| `byte_at(i)` | `Int` | byte value at index `i` (0..255), or `-1` if out of range; allocates nothing |
| `trim()` | `Str` | new string with leading/trailing ASCII whitespace removed |
| `split(delim)` | `List[Str]` | split on a delimiter; empty delim => one whole-string piece; `""` => one empty piece |
| `to_upper()` | `Str` | ASCII uppercase mapping (fresh copy) |
| `to_lower()` | `Str` | ASCII lowercase mapping (fresh copy) |
| `repeat(n)` | `Str` | the string repeated `n` times; empty when `n <= 0` |
| `to_float()` | `Result[Float, Str]` | parse a full float literal; `err` on empty/junk/overflow |

```aegis
let s = "  a,b,c  "
let t = s.trim()            // "a,b,c"
let parts = t.split(",")    // List[Str] ["a","b","c"]
let joined = parts.join("|") // "a|b|c"
let up = "abc".to_upper()   // "ABC"
let bang = "ha".repeat(3)   // "hahaha"
```

`trim`/`split` allocate: `trim` returns a `Str`, `split` returns a
`List[Str]`. Both are compiler builtins because they need substring
construction there is no source primitive for. They validate their arguments
semantically: `s.split(42)` reports
`split delimiter must be a String, got Int`.

## Sealed `impl String` methods

`starts_with` / `ends_with` / `contains` are defined as ordinary methods on
the sealed builtin target in `stdlib/mathstr.aegis` and compose with the
builtins above. `List[Str].join(separator)` produces a string from the
elements; the separator must be a `String`.

`String.to_int()` is also a sealed `impl String` method in
`stdlib/mathstr.aegis`. It parses a signed decimal integer and returns
`Result[Int, String]`: `"42".to_int()` is `ok(42)`, `"-17".to_int()` is
`ok(-17)`, and empty input or a non-digit character yields `err(...)`. This
is the primitive for argv parsing with `argc()` / `arg(i)`.

### Slicing, search and padding

| Method | Returns | Notes |
| --- | --- | --- |
| `index_of(sub)` | `Int` | first index of `sub`, or `-1` when absent; `""` yields `0` |
| `substring(start, end)` | `Str` | half-open `[start, end)`; `requires 0 <= start <= end <= length` |
| `replace(from, to)` | `Str` | every non-overlapping `from`; empty `from` returns self |
| `is_digit()` | `Bool` | one-char `"0"`..`"9"` |
| `is_alpha()` | `Bool` | one-char ASCII letter |
| `is_space()` | `Bool` | space, `\t`, `\n`, or `\r` |
| `pad_left(width, fill)` | `Str` | left-pad with `fill` toward `width` (no-op once wide enough) |
| `pad_right(width, fill)` | `Str` | right-pad with `fill` toward `width` |

```aegis
let w = "hello world"
w.index_of("world")       // 6
w.substring(0, 5)         // "hello"
w.replace("o", "0")       // "hell0 w0rld"
"7".pad_left(3, "0")      // "007"
"7".is_digit()            // true
```

These methods are either compiler builtins over the string runtime
(`index_of`, `substring`, `replace`) or ordinary Aegis code built from char
indexing and `+` (`is_digit`, `is_alpha`, `is_space`, `pad_left`,
`pad_right`). `substring`, `trim` and `split` are zero-copy: the result
borrows the source string's bytes instead of copying them (a performance
detail — the values behave like any other immutable `Str`).

### Unicode (UTF-8)

`length()`, `s[i]` and `loop c in s` remain **byte**-based (see the notes
below); these five methods operate on code points instead:

| Method | Returns | Notes |
| --- | --- | --- |
| `char_count()` | `Int` | number of code points; each invalid byte counts as one |
| `char_at(i)` | `Str` | the i-th code point (1-4 bytes); out of range yields `""` |
| `byte_index_of_char(ch)` | `Int` | byte offset of `ch`'s first code point, matched only at code-point boundaries; `-1` when absent (`-1` for an empty `ch`) |
| `to_lower_utf8()` | `Str` | Unicode simple lowercase mapping |
| `to_upper_utf8()` | `Str` | Unicode simple uppercase mapping |

```aegis
"héllo".char_count()             // 5  (length() == 6)
"héllo".char_at(1)               // "é"
"日本語".byte_index_of_char("本")    // 3
"ÄÖÜ".to_lower_utf8()            // "äöü"
"ПРИВЕТ".to_lower_utf8()         // "привет"
```

Notes:

- **Simple case mapping** (Unicode 16.0.0 tables): per-code-point only, so
  there are no contextual or full foldings — `"Σ".to_lower_utf8()` is `"σ"`
  in every position (never final sigma `ς`) and `"ß".to_upper_utf8()` stays
  `"ß"` (never `SS`). ASCII output is identical to `to_lower()` /
  `to_upper()`.
- **Invalid UTF-8 bytes pass through unchanged** during case mapping and
  count as one character each — strings remain arbitrary byte sequences,
  so ill-formed input never throws.
- `byte_index_of_char` scans at code-point boundaries, so a continuation
  byte that merely resembles part of `ch` inside another character never
  matches (unlike `index_of`, which is a raw byte search).

## Map operations

`Map` is a native hash container with the following builtins:

| Method | Requires | Returns | Notes |
| --- | --- | --- | --- |
| `length()` | - | `Int` | |
| `contains(k)` | - | `Bool` | |
| `insert(k, v)` | `mut` map | `Int` | upserts, returns new length |
| `remove(k)` | `mut` map | `Bool` | `true` if key was present, `false` if absent |
## Interpolation notes and gotchas

- **Braces**: Unescaped { starts a hole; literal { and } must be written as \{ and \}.
- **String literals inside interpolation**: String literals are not supported inside interpolation expressions. Extract to a variable first.
- **Holes must be str()-able**: Only Int, Float, Bool, String/Str. Containers like List/Map are rejected.
- **Format specifiers**: See above; type must match (e.g. Float needs g).
- **Multiline expressions**: Keep interpolation expressions on a single line where possible; complex multiline boolean expressions may not parse in all positions.
