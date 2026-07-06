# Idiomatic MoonBit Patterns

Use this file when the question is not just "will this compile" but "is this the MoonBit way to write it".

## Prefer Package-Local Organization

- Group related declarations into small cohesive `.mbt` files inside one package.
- Move declarations freely within the same package when refactoring.
- Treat file names as organization only.

## Prefer Explicit Public Surfaces

- Keep public APIs small.
- Review `.mbti` whenever public behavior may have moved.
- Expose public concrete types only when construction, pattern matching, or field access is intentionally part of the API.

## Prefer Views Over Copies

- Use `StringView`, `BytesView`, and `ArrayView[T]` before allocating new values.
- Convert back to owning values only when ownership is actually needed.

## Prefer Pattern Matching

- Use `match`, `is`, `guard`, and structured patterns instead of deeply nested manual branching.
- Prefer map/json/array patterns when the domain already matches those shapes.

## Prefer Labeled Parameters For Config-Like Calls

- Use labeled and optional parameters when a call site would otherwise become positional noise.
- Keep simple arithmetic/data functions positional unless labels genuinely improve readability.

## Prefer Methods Only When Behavior Belongs To The Type

- Use methods for operations that semantically belong to the owning type.
- Use ordinary functions when the operation is cross-cutting, package-level, or clearer as a free function.

## Prefer Snapshot-Oriented Testing For Structured Output

- Use `inspect`, `debug_inspect`, and `json_inspect` for stable expectation surfaces.
- Use `README.mbt.md` examples when documentation should also be validated.

## Prefer Structured Error APIs

- Use concrete error types when callers may need to branch on failure modes.
- Use plain propagation in `raise` contexts.
- Reserve panic-style behavior for exceptional boundaries, not normal library control flow.

## Prefer Real Package Examples Over Invented Style

- If a package has `README.mbt.md`, treat it as the first idiomatic usage reference.
- If `moonbitlang/core` already has a package solving the same problem, prefer its style and API patterns over inventing new local conventions.

## Prefer Toolchain Feedback Early

- `moon check` first
- targeted `moon test` second
- `moon fmt` before handoff
- `moon info` when public API stability matters
