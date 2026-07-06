# Abstractions, Packages, and Visibility

## Methods

- A method is a top-level function attached to a type via `Type::method`.
- Dot syntax works when the first parameter is the owning type.
- Method lookup is intentionally simple and package-sensitive.
- Private local methods for foreign types are allowed as an exception, but do not treat them as open extension methods in the public API sense.

## Traits

- Traits model ad-hoc polymorphism and operator overloading.
- Implementations may have default methods.
- `Trait::method(...)` direct invocation is normal and often clearer than forcing dot syntax.
- Trait-object usage exists, but object safety restrictions apply.

## Operator Overloading

- Arithmetic and bitwise operators map to builtin traits.
- indexing, setting, and slicing rely on method aliases with required signatures.
- If overloading a view operator, keep the result semantics obvious and consistent with core packages.

## Packages and Modules

- A module has `moon.mod`.
- A package has `moon.pkg`.
- Import paths are module-relative package paths, not file names.
- The default alias is the last path segment.
- `prelude` is special and always available for unqualified resolution.

## Visibility Model

- functions and values default to package-private
- types and traits have richer visibility states
- `pub` often means readable outside, not necessarily constructible/mutable outside
- `pub(all)` is the fully open form for concrete public construction/use

For public types, keep the API boundary intentional:

- use abstract types to hide representation
- use readonly public types when callers may inspect but should not construct/mutate
- use fully public concrete types only when external construction/pattern matching is part of the API

## Coherence Rules That Affect Design

- only the package that defines a type can define its public methods
- only the type package or trait package can define a trait implementation for that pair

Implication: when designing reusable APIs, put public concrete types in the package that should own their methods and ergonomics.

## `using` and Re-exports

- Use `using` for ergonomic import or facade export.
- Do not use re-export tricks to hide true ownership of public concrete types if method lookup clarity matters.

## Internal Packages

- `.../internal/...` packages restrict visibility to the owning subtree.
- Use them for helpers, parsers, engines, and lower-level implementation details.
- Do not place public-facing concrete API ownership there unless the design intentionally hides those details.
