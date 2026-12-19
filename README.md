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
- Byte offsets plus 1-based line and column information in `ParseError`.
- Linear output construction through Slopium's `std:builder`.

Parsed objects preserve member order and repeated names, as RFC 8259 permits
syntactically. `object-insert` rejects repeated names so newly built objects use
the interoperable unique-name form recommended by the RFC.

## Install

```toml
[dependencies]
std = { toolchain = true }
jsonlop = { git = "https://github.com/keepinfov/jsonlop.git", tag = "v0.3.0" }
```

## Parse and inspect

`parse` is the only parsing entry point. It returns the value or a detailed
`ParseError`; no second API silently discards the error.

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

`stringify-checked` and `stringify-pretty-checked` return
`SerializeError:NonFiniteNumber` for `NaN` or infinity and
`SerializeError:InvalidUtf8String` for malformed string bytes.

The non-checked functions are deliberately lossy but always emit valid JSON:
they write non-finite floats as `null` and replace malformed UTF-8 with U+FFFD.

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
