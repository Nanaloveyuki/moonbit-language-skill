# Core Package Index

## Read This File For

- deciding which `moonbitlang/core` package family to inspect
- mapping a user task to a real `moonbitlang/core` package family

## Package Families

### Language entry and common re-exports

- `prelude`
- `builtin`
- `debug`
- `error`
- `abort`
- `env`

### Primitive and scalar types

- `bool`, `byte`, `bytes`, `char`
- `int`, `int16`, `int64`, `uint`, `uint16`, `uint64`
- `float`, `double`, `bigint`, `math`, `cmp`, `unit`, `tuple`, `ref`

### Collections and iteration

- `array`, `list`, `lazy_list`, `deque`, `queue`, `priority_queue`
- `hashmap`, `hashset`, `set`, `sorted_map`, `sorted_set`, `immut`
- `range`, `lazy`

### Text, parsing, and data interchange

- `string`, `strconv`, `encoding`, `buffer`, `json`

### CLI, tests, randomness, coverage, benchmarking

- `argparse`, `test`, `quickcheck`, `random`, `coverage`, `bench`

### Low-level or specialized

- `v128`
- `internal`

## Routing Examples

- string processing or regex: `string`, then possibly `encoding` or `strconv`
- JSON parsing / structured snapshots: `json`
- command-line parsing: `argparse`
- executable test helpers and snapshots: `test`
- container choice questions: `array`, `set`, `sorted_map`, `hashmap`, `queue`, `deque`

Then read `21-core-package-atlas.md` for the more detailed categorized atlas.
