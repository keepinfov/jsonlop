# jsonlop

High-performance, RFC 8259-compliant JSON parser and serializer written in [Slopium](https://github.com/keepinfov/slopium). Requires toolchain 0.13.0 or later.

## Features

- **Fast Zero-Copy Scanning**: Direct substring fast-path for unescaped string literals without intermediate byte allocations.
- **Full RFC 8259 Compliance**:
  - Objects, Arrays, Strings, Numbers (Integers and Floats with exponent / scientific notation `1.5e3`, `-4.2E+2`), Booleans, Null.
  - Unicode escape sequences (`\uXXXX`), full UTF-8 encoding (1, 2, 3, and 4 bytes), and surrogate pairs (`\uD83D\uDE00`).
- **Comprehensive AST (`JsonValue`)**:
  - `Null`, `(Bool bool)`, `(Int i64)`, `(Float f64)`, `(Str String)`, `(Arr (List JsonValue))`, `(Obj (List JsonMember))`.
  - Type predicates (`is-null`, `is-bool`, `is-int`, `is-float`, `is-number`, `is-str`, `is-arr`, `is-obj`).
  - Safe accessors (`as-bool`, `as-int`, `as-float`, `as-str`, `get-field`, `get-index`, `arr-len`, `obj-len`).
  - Recursive structural equality (`json-equals`).
- **Serializer**:
  - Compact `stringify`.
  - Pretty-printed `stringify-pretty` with customizable indentation.
  - Full escape encoding for quotes, backslashes, and control characters.
  - Linear-time output: everything is written into one byte buffer and turned
    into a `String` once, so serializing never goes quadratic in the number of
    pieces it assembles.
- **Fluent Tree Builders**: `obj-empty`, `obj-add`, `arr-empty`, `arr-add`.
- **CLI Utility**: Command-line tool for minifying, formatting, and benchmarking.

## Installation / Usage in Slopium

Add to your `Slopium.toml`:

```toml
[dependencies]
std = { toolchain = true }
jsonlop = { git = "https://github.com/keepinfov/jsonlop.git", tag = "v0.2.0" }
```

### Example

```lisp
(take jsonlop:lib parse stringify stringify-pretty get-field as-str as-int)
(take std:prelude Result Option)
(take std:io println)

(fn main () -> i32
  (let payload "{\"name\":\"Alice\",\"score\":100}")
  (match (parse (& payload))
    ((Result:Ok val)
      (do
        (let name-field "name")
        (match (get-field (& val) (& name-field))
          ((Option:Some nv)
            (match (as-str (& nv))
              ((Option:Some s) (println (& s)))
              ((Option:None) ())))
          ((Option:None) ()))
        (let pretty (stringify-pretty (& val) 2))
        (println (& pretty))
        0))
    ((Result:Err err) 1)))
```

## CLI Usage

```sh
# Run default demo
slopium run

# Minify JSON string
slopium run -- --minify '{"key": "value", "items": [1, 2]}'

# Pretty-print JSON string
slopium run -- --pretty '{"key": "value", "items": [1, 2]}'

# Parse and format a file
slopium run -- --file /path/to/data.json

# Run benchmark (reports elapsed CPU time via clock(3))
slopium run -- --bench
```

## Running Tests

```sh
slopium test
```
