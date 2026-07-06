# MoonBit Syntax Structure

Use this file when the task is: "show me the MoonBit shape first".

## Module and Package Structure

### `moon.mod`

Use `moon.mod` to describe the module.

Typical shape:

```text
name = "user/project"
version = "0.1.0"
readme = "README.md"
repository = "https://..."
license = "Apache-2.0"
keywords = [ "..." ]
warnings = "+..."
```

### `moon.pkg`

Use `moon.pkg` to describe one package.

Typical concerns:

- `import`
- test imports / wbtest imports
- `is-main`
- package-local options

## Common Top-Level Shapes

### Public function

```moonbit
pub fn add(x : Int, y : Int) -> Int {
  x + y
}
```

### Private helper function

```moonbit
fn normalize_name(s : String) -> String {
  ...
}
```

### Generic function

```moonbit
pub fn map_id[T](xs : Array[T]) -> Array[T] {
  xs
}
```

### Function with labeled and optional parameters

```moonbit
fn connect(
  host : String,
  port~ : Int,
  timeout_ms? : Int = 1000,
  token? : String,
) -> Unit {
  ...
}
```

Call shape:

```moonbit
connect("localhost", port=8080)
connect("localhost", port=8080, timeout_ms=3000)
connect("localhost", port=8080, token="abc")
```

### Error-raising function

```moonbit
fn parse_value(s : String) -> Int raise ParseError {
  ...
}
```

### Explicit non-raising function

```moonbit
fn normalize(s : String) -> String noraise {
  ...
}
```

### Async function

```moonbit
async fn fetch_data(id : String) -> Data {
  ...
}
```

### Async entrypoint

```moonbit
async fn main {
  ...
}
```

### Test block

```moonbit
test "name" {
  inspect(value, content="...")
}
```

### Async test block

```moonbit
async test "name" {
  ...
}
```

## Types

### Struct

```moonbit
pub(all) struct Point {
  x : Int
  y : Int
} derive(Debug, Eq)
```

### Enum

```moonbit
pub(all) enum Result[T, E] {
  Ok(T)
  Err(E)
} derive(Debug, Eq)
```

### Type alias

```moonbit
type UserId = Int
```

## Visibility Shapes

### Abstract type by default

```moonbit
struct Counter {
  value : Int
}
```

### Read-only public type

```moonbit
pub struct Config {
  name : String
  path : String
}
```

### Fully public concrete type

```moonbit
pub(all) struct Token {
  value : String
}
```

### Private field inside public type

```moonbit
pub(all) struct State {
  pub_value : Int
  priv secret : String
}
```

## Methods

### Method owned by a type

```moonbit
pub fn Point::length(self : Point) -> Double {
  ...
}
```

### Constructor-style method

```moonbit
pub fn Point::Point(x~ : Int, y~ : Int) -> Point {
  { x, y }
}
```

### Method with labeled parameters

```moonbit
pub fn Cache::get_or(self : Cache[K, V], key : K, fallback~ : V) -> V {
  ...
}
```

## Traits and Implementations

### Trait

```moonbit
pub trait Render {
  render(Self) -> String
}
```

### Trait implementation

```moonbit
pub impl Render for Point with render(self) {
  "(\{self.x}, \{self.y})"
}
```

### Derive shape

```moonbit
pub(all) enum Event {
  Open
  Close
} derive(Debug, Eq, ToJson)
```

### Empty impl shape

```moonbit
impl Default for MyType
```

## Control Flow Skeletons

### Pattern match

```moonbit
match value {
  Some(x) => ...
  None => ...
}
```

### `if` with `is`

```moonbit
if value is Some(x) {
  ...
} else {
  ...
}
```

### Guard

```moonbit
guard cond else {
  fail("...")
}
```

### Functional loop

```moonbit
for i = 0, j = n; i < j; {
  continue i + 1, j
} nobreak {
  ...
}
```

### Iteration loop

```moonbit
for item in items {
  ...
}
```

### While with pattern-like flow

```moonbit
while input.next() is Some(token) {
  ...
}
```

## Error Handling Skeletons

### Raise

```moonbit
raise ParseError::InvalidInput
```

### Try/catch/noraise

```moonbit
try work() catch {
  err => ...
} noraise {
  value => ...
}
```

### Generic error-polymorphic callback shape

```moonbit
fn use_callback[T, E : Error](f : () -> T raise? E) -> T raise? E {
  f()
}
```

## Package and Import Shapes

### Package-qualified import usage

```moonbit
let obj = @json.parse("{}")
let arr = @array.sort([3, 1, 2])
```

### `using` import shape

```moonbit
using @json

let obj = parse("{}")
```

### Public facade re-export

```moonbit
pub using @json { parse, stringify, type Json }
```

### Internal package mental model

```text
my_mod/
  moon.mod
  moon.pkg
  top.mbt
  internal/
    parser/
      moon.pkg
      parser.mbt
```

## Package Usage Skeletons

### Qualified package call

```moonbit
let value = @json.parse("{}")
```

### Re-export with `using`

```moonbit
pub using @pkg { parse, type Node }
```

## Test File Naming Shapes

### Blackbox test file

```text
user_test.mbt
```

Use for public API tests.

### Whitebox test file

```text
user_wbtest.mbt
```

Use when testing private/internal package details.

### README-based doc test

```text
README.mbt.md
```

Use for executable examples and package-facing documentation.

## Documentation and Tests

### Docstring example

````moonbit
///|
/// Summary.
///
/// ```mbt check
/// test {
///   inspect(add(1, 2), content="3")
/// }
/// ```
pub fn add(x : Int, y : Int) -> Int {
  x + y
}
````

### Snapshot style

```moonbit
debug_inspect(value, content="...")
json_inspect(value, content={ ... })
```

### Panic test name shape

```moonbit
test "panic empty input" {
  ignore(work([]))
}
```

## Common File Set Shape

```text
pkg/
  moon.pkg
  top.mbt
  helpers.mbt
  README.mbt.md
  pkg.generated.mbti
  feature_test.mbt
  detail_wbtest.mbt
```

## Quick Rules

- Use `pub`, `pub(all)`, and default visibility deliberately.
- Use labeled parameters for configuration-like call sites.
- Use `_test.mbt` for public behavior and `_wbtest.mbt` for internal behavior.
- Use `README.mbt.md` when examples should double as documentation and tests.
- Use `@pkg.fn` when ownership is unclear or while reading unfamiliar code.
- Use methods when the operation belongs to the type, not just because dot syntax looks nicer.

## Heuristics

- Use explicit top-level types.
- Use package-qualified imports when reading unfamiliar code.
- Use methods when behavior semantically belongs to the type.
- Use `README.mbt.md` examples as the preferred public syntax reference for a package.
