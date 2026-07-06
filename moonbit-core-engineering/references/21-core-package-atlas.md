# Core Package Atlas

All package import paths below are under `moonbitlang/core/<pkg>` unless otherwise stated.

## Foundation

- `prelude` — implicit common surface: arrays, maps, sets, iterators, json, regex, failures, assertions
- `builtin` — builtin-facing helpers and traits used by the language/runtime surface
- `debug` — debug traits and inspection helpers
- `error` — error helpers and typed error support
- `abort` — abort-oriented helpers
- `env` — environment access

## Scalar Types and Numeric Support

- `bool`
- `byte`
- `char`
- `int`, `int16`, `int64`
- `uint`, `uint16`, `uint64`
- `float`, `double`
- `bigint`
- `math`
- `cmp`
- `unit`
- `tuple`
- `ref`

## Byte and Text Processing

- `bytes` — immutable byte sequences
- `buffer` — builder-style byte construction
- `encoding` — encoding helpers such as UTF codecs
- `string` — strings, views, regex APIs, parsing bridges
- `strconv` — string-to-number and related conversion/parsing helpers
- `json` — parsing, transformation, stringify, typed conversion

## Collections and Traversal

- `array`
- `list`
- `lazy_list`
- `deque`
- `queue`
- `priority_queue`
- `hashmap`
- `hashset`
- `set`
- `sorted_map`
- `sorted_set`
- `range`
- `lazy`
- `immut`

## Developer Quality and Tooling Support Inside Core

- `test` — assertions and snapshots
- `quickcheck` — property-style support
- `random` — randomness utilities
- `coverage` — coverage support
- `bench` — benchmark helpers
- `argparse` — declarative CLI parsing

## Specialized

- `v128` — SIMD-oriented functionality
- `internal` — implementation support packages, not ordinary first-stop API packages

## Practical Selection Heuristics

- Need general-purpose text work: start with `string`
- Need structured external data: start with `json`
- Need human/CLI parsing: start with `argparse` or `strconv`
- Need snapshots or assertion helpers: start with `test`
- Need resizable sequence: start with `array`
- Need stable ordered keyed lookup: inspect `sorted_map`
- Need hash-based keyed lookup: inspect `hashmap`
- Need insertion-order map literal ergonomics at language level: remember `Map` is prelude-visible
