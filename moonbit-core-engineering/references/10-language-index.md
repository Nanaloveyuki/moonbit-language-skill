# Language Index

## Read This File For

- deciding which MoonBit semantic area applies
- routing quickly without reading all language notes

## Topic Map

### Core syntax and data model

Read `14-syntax-structure.md` for:

- common file-level declaration shapes
- `fn`, `test`, `async fn`, `struct`, `enum`, `trait`, `impl`
- method declaration skeletons
- `moon.mod` / `moon.pkg` mental structure
- quick copyable syntax templates

Read `15-common-pitfalls.md` for:

- common non-MoonBit habits that leak in from Rust/JS/OO languages
- package, visibility, trait, async, and testing mistakes

Read `16-idiomatic-moonbit.md` for:

- patterns that are more maintainable and more aligned with real MoonBit package style
- when to prefer views, package-local organization, snapshots, and structured APIs

Read `11-language-fundamentals.md` for:

- numeric, string, char, byte, bytes, array, tuple, ref, option, result
- overloaded literals
- array and string views
- pattern matching, range patterns, map/json patterns, regex matching
- pipelines, cascade, spread, `is`, regex literals
- functional loops and invariants

### Abstractions and package model

Read `12-language-abstractions.md` for:

- methods and dot syntax
- traits, implementations, object safety
- operator overloading
- package/module boundaries
- `using`, aliases, internal packages
- visibility and access control

### Runtime and quality model

Read `13-language-runtime-and-quality.md` for:

- typed errors and `raise`
- `try ... catch ... noraise`
- snapshot tests and blackbox/whitebox tests
- async functions and task groups
- proof-oriented code and `moon prove`

## Semantic Rules Worth Remembering

- Package, not file, is the compilation unit.
- Prelude names are implicitly available; builtin names are compiler-known, not imported.
- Methods belong to types and are package-sensitive.
- Trait coherence matters: not every package may add every impl.
- Async calls are tracked statically; no `await` keyword.
- Verification is a separate proof model, not ordinary runtime checking.
