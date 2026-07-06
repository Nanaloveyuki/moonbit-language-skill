# Common MoonBit Pitfalls

Use this file when code looks plausible but still feels "not MoonBit enough" or likely to fail on syntax, package, or API-shape details.

## Syntax Pitfalls

- Do not write Rust-style `?` for propagation in new code.
- Do not write `await`; MoonBit async has no `await` keyword.
- Do not assume file names create namespaces.
- Do not add `return` everywhere; last-expression style is normal.
- Do not use `++` or `--`.
- Do not forget explicit top-level type annotations.
- Do not forget `///|` block boundaries when editing code in block-structured packages.

## Package and Import Pitfalls

- Do not treat a directory without `moon.pkg` as a standalone package.
- Do not call package functions without importing the package when import is required.
- Do not confuse prelude-visible names with builtin compiler-known names.
- Do not invent `@file.symbol`; package qualification is by package alias or full package path.
- Do not put public concrete API ownership into `internal/...` unless the API is intentionally hidden.

## Method and Trait Pitfalls

- Do not define methods as if MoonBit were class-based OO; methods are top-level functions owned by a type.
- Do not assume any package may add any impl; coherence rules restrict who may define trait impls.
- Do not force dot syntax when `Trait::method(...)` is clearer.
- Do not hide true type ownership if method ergonomics matter.

## Visibility Pitfalls

- Do not assume `pub` means fully constructible outside the package.
- Do not expose a public API in terms of private types.
- Do not choose `pub(all)` by default for every type.

## Error Handling Pitfalls

- Do not use `try!` when plain propagation is the intended behavior.
- Do not collapse all domain errors into generic `Error` too early.
- Do not forget `noraise` when a function is required to reject raising behavior.
- Do not overuse panic-style flows in normal library APIs.

## Async Pitfalls

- Do not write async code as if it were JavaScript or Rust async/await syntax.
- Do not assume async support is equally mature on every backend.
- Do not spawn unmanaged orphan work when task-group structure is expected.

## Test Pitfalls

- Do not put blackbox assertions in `_wbtest.mbt` when the goal is public-API verification.
- Do not update snapshots blindly.
- Do not forget that `README.mbt.md` examples can be part of the executable test surface.
- Do not ignore `.mbti` diffs when a change claims to be implementation-only.

## Review Heuristics

If MoonBit code looks wrong, check in this order:

1. package boundary
2. visibility shape
3. method/trait ownership
4. error signature
5. test file kind
6. public API drift via `.mbti`
