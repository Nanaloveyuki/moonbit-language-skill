# Language Fundamentals

## Built-in Data and Literals

- `Unit` is a real type with value `()`.
- Numeric literals default by context; literal overloading is common and idiomatic.
- `String` stores UTF-16 code units.
- `Char` is a Unicode code point.
- `Byte` and `Bytes` use byte/bytes literal forms `b'...'` and `b"..."`.
- Array literal overloading can target `Array`, `FixedArray`, `String`, and `Bytes` depending on expected type.

## String and Byte Reality

- Prefer Unicode-safe string operations when character boundaries matter.
- `s[i]` is code-unit oriented; `get_char` is character-safe.
- Use `StringView`, `BytesView`, and `ArrayView[T]` to avoid copies.
- For UTF-8 encode/decode, import the relevant encoding package rather than inventing custom conversions.

## Containers and Views

- `Array[T]` is growable.
- `FixedArray[T]` is fixed-size.
- `Map` preserves insertion order.
- `Json` supports literal overloading and pattern matching.
- Views are the default zero-copy slice tool; convert back only when ownership is needed.

## Control Flow and Matching

- Pattern matching is central, including arrays, maps, json, ranges, and regex-oriented forms.
- `is` introduces binders into boolean-flow contexts.
- Guard conditions do not contribute to exhaustiveness.
- Functional `for` loops are preferred when they improve reasoning and invariants.

## Errors In Surface Syntax

- Do not add Rust-style `?` or old propagation syntax in new code.
- Normal calls propagate inside `raise` functions.
- Use `try!` only when abort-on-error is intended.

## String Construction Syntax

- Ordinary interpolation uses `"... \{expr} ..."`.
- Multi-line plain strings use `#|`.
- Multi-line interpolated strings use `$|`.
- Interpolation expressions must stay single-line.

## Regex Surface Model

- Prefer regex literals `re"..."` and regex match expressions over deprecated `lexmatch` in new code.
- Regex literal syntax is regex-oriented, not string-escape-oriented.
- Some familiar shorthand escapes like `\d` are not supported; prefer POSIX classes.

## Proof-Friendly Loop Style

- Use `where { ... }` on functional loops for invariants and reasoning when proofs or correctness arguments matter.
- For trivial iteration, use `for .. in` instead of forcing proof-heavy structure.

## Practical Rules

- Prefer explicit types on top-level definitions.
- Prefer package-level helpers over file-level assumptions.
- Prefer views, pattern matching, and literal overloading before introducing conversion helpers.
