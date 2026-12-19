# jsonlop

Fast, RFC 8259 JSON parsing and serialization for
[Slopium](https://github.com/keepinfov/slopium) 0.15.0 or later.

## What it provides

- Strict JSON grammar for objects, arrays, strings, numbers, booleans and null.
- Integer, fraction and exponent numbers, with finite `f64` range checking.
- UTF-8 validation, `\uXXXX` decoding and strict UTF-16 surrogate pairs.
- Typed `JsonArray` and `JsonObject` containers, so array and object builders
  cannot be mixed accidentally.
- Compact, pretty, checked and explicitly lossy serialization.
- Configurable input-size and nesting-depth limits for untrusted input.
- Byte offsets plus 1-based line and column information in `ParseError`.
- Linear output construction through Slopium's `std:builder`.

Parsed objects preserve member order and repeated names, as RFC 8259 permits
syntactically. `object-insert` rejects repeated names so newly built objects use
the interoperable unique-name form recommended by the RFC.

## Install

The tagged dependency below selects the existing `v0.3.0` release. The number
normalization and configurable limits described in this working tree are
unreleased; they are not provided by that tag. Use a reviewed, remotely
available commit containing those changes once it is published, and let
`Slopium.lock` retain the resolved commit and package checksum.

```toml
[dependencies]
std = { toolchain = true }
jsonlop = { git = "https://github.com/keepinfov/jsonlop.git", tag = "v0.3.0" }
```

## Parse and inspect

`parse` returns the value or a detailed `ParseError`; no second API silently
discards the error. It applies `default-limits` (16 MiB of input and 128 levels
of nested containers). `parse-with-limits` accepts an explicit `Limits` value
when a caller needs different bounds.

```lisp
(take jsonlop:lib JsonValue parse as-object object-get as-string)
(take std:prelude Result Option)
(take std:io println)

(fn main () -> i32
  (let source "{\"name\":\"Alice\",\"score\":100}")
  (match (parse &source)
    ((Result:Err _) 1)
    ((Result:Ok value)
      (match (as-object &value)
        ((Option:None) 1)
        ((Option:Some object)
          (match (object-get &object &"name")
            ((Option:None) 1)
            ((Option:Some field)
              (match (as-string &field)
                ((Option:None) 1)
                ((Option:Some name)
                  (println &name)
                  0|)
```

Accessors clone their result because a reference cannot leave the Slopium
function that created it. Matching directly on the public AST remains available
when a caller wants to keep a borrow inside one scope.

## Limits

`Limits` carries two bounds for untrusted input:

- `max-bytes` caps the input length. `parse-with-limits` checks it before
  scanning and returns a `ParseError` with message
  `input exceeds maximum byte limit` when `len(src) > max-bytes`.
- `max-depth` caps how many arrays and objects may nest. A top-level container
  counts as depth 1, so `max-depth` 0 allows only scalar top-level values.
  Parsing stops at the first container past the limit with a `ParseError`
  whose message is `maximum nesting depth exceeded`.

`default-limits` returns 16 MiB (`16777216` bytes) and depth 128. `limits-new`
builds a custom value, and `limits-max-bytes` / `limits-max-depth` read its
fields.

```lisp
(take jsonlop:lib Limits parse-with-limits limits-new)
(take std:prelude Result)

(fn parse-small () -> i32
  (let limits (limits-new 4096 32))
  (let source "[1,2,3]")
  (match (parse-with-limits &source &limits)
    ((Result:Ok _) 0)
    ((Result:Err _) 1)))
```

## Number handling

Decimal exponents are normalized together with the significant mantissa, so
large exponents cancelled by leading or trailing zeros remain finite. Signed
zero is preserved for zero mantissas and underflow; true overflow is rejected.
Regression tests cover exact f64 boundary bits and long-mantissa rounding ties.

## Build JSON safely

Arrays append infallibly. Object insertion returns `BuildError:DuplicateKey`
without changing the object.

```lisp
(take jsonlop:lib
  JsonValue BuildError array-new array-push object-new object-insert
  json-int json-string json-array json-object)
(take std:prelude Result)

(fn make-document () -> (Result JsonValue BuildError)
  (let mut scores (array-new))
  (array-push &mut scores (json-int 100))

  (let mut object (object-new))
  (try (object-insert &mut object "name" (json-string "Alice")))
  (try (object-insert &mut object "scores" (json-array scores)))
  (Result:Ok (json-object object)))
```

## Serialize

```lisp
(take jsonlop:lib JsonValue stringify-checked)
(take std:prelude Result)
(take std:io println)

(fn print-json ((value &JsonValue)) -> i32
  (match (stringify-checked value)
    ((Result:Err _) 1)
    ((Result:Ok text)
      (println &text)
      0)))
```

`stringify-checked` and `stringify-pretty-checked` apply `default-limits` and
return `SerializeError:NonFiniteNumber` for `NaN` or infinity,
`SerializeError:InvalidUtf8String` for malformed string bytes, and
`SerializeError:DepthLimitExceeded` when the tree nests deeper than 128
containers. `stringify-checked-with-limits` and
`stringify-pretty-checked-with-limits` take an explicit `Limits` and enforce its
`max-depth`; during serialization `max-bytes` is not used because it bounds
parse input.

The non-checked functions are deliberately lossy and do not enforce depth
limits, but they always emit valid JSON: they write non-finite floats as `null`
and replace malformed UTF-8 with U+FFFD.

## Public model

`JsonValue` has these variants:

```text
Null
Bool(bool)
Int(i64)
Float(f64)
Str(String)
Arr(JsonArray)
Obj(JsonObject)
```

The library exports full-word constructors, predicates and accessors such as
`json-string`, `json-array`, `json-object`, `is-string`, `is-array`,
`is-object`, `as-string`, `as-array` and `as-object`. Container operations are
`array-get`, `array-len`, `object-get` and `object-len`.

`json-equals` compares recursively. Array order matters; object member order
does not. Repeated object members are compared with their full multiplicity.

## CLI

```sh
slopium run
slopium run -- --minify '{"key": "value", "items": [1, 2]}'
slopium run -- --pretty '{"key": "value", "items": [1, 2]}'
slopium run -- --file /path/to/data.json
slopium run -- --bench
```

The benchmark uses `std:time:monotonic`, not a platform-specific `extern`.

## Verify

```sh
slopium fmt --check
slopium check --frozen
slopium test --frozen
slopium test --release --frozen
```

## Typed fields (unreleased source API)

`required-bool/int/float/string/array/object` read a named field from a borrowed
`JsonValue` object and return `Result<T, DecodeError>`. Their `optional-*` siblings
return `Result<Option<T>, DecodeError>`: only an absent field is `None`. Explicit
`null`, the wrong type and a non-object root are errors. Float fields require a
JSON Float, not an Int; there is no string or numeric coercion. Returned strings
and containers are owned copies, and parsed duplicate fields retain the existing
first-member policy.

`DecodeError:Missing` records the expected `JsonKind`; `WrongType` also records
the actual kind. `error-path`, `error-expected` and `error-actual` expose these
values. Paths are JSON Pointers (`~` becomes `~0`, `/` becomes `~1`); the root is
`""` and an empty field name is `"/"`. `kind-name` renders kinds for diagnostics.
These additions are not part of the existing `v0.3.0` tag.

`at-field(result, field)` and `at-index(result, u64-index)` prepend escaped
context to one failed decode, leaving successes unchanged. Apply inner context
first: a missing `/name` wrapped by index 2 and field `items` becomes
`/items/2/name`.

`collect(&mut errors, result)` returns `Some(value)` or appends the error and
returns `None`. Independent fields are still evaluated after failures; error
order is extraction order. Build the candidate only when its required values
are present, then call `validated(errors, candidate)`. It returns a value only
when errors are empty **and** the candidate is `Some`; any recorded error
rejects even a supplied candidate. `None` with no recorded errors is an empty
error-list failure, never an accepted partial value. These helpers do not impose
a schema, invent defaults or replace application-level domain checks.

### Request/response example

[`src/request-example.slp`](src/request-example.slp) is a compiled, tested example
using only the public `lib` surface: it decodes `name: String`, `age: i64` and
an optional `active: bool`, reports every independent field failure, and builds
a response through the existing duplicate-checking object builder. It does not
perform domain validation such as age ranges; that belongs to the application.
The optional value stays optional in the request and is omitted from the response
when absent. No macro, schema generator or compiler-specific handler syntax is
needed. The example module is not a new schema framework or stable application
model API.

The extraction step is ordinary library code:

```slopium
(let mut errors (list) : (List DecodeError))
(let name (collect &mut errors (required-string value &"name")))
(let age (collect &mut errors (required-int value &"age")))
(let active (collect &mut errors (optional-bool value &"active")))
```

Match these owned `Option` values to build a candidate, then call
`validated(errors, candidate)`; the linked example includes the complete code.
