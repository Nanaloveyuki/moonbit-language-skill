# Grounded Package Notes For `moonbitlang/core`

## `prelude`

Summarized from real `moonbitlang/core` package docs and code structure:

- `prelude` re-exports high-frequency types, traits, functions, and constants.
- It includes `Array`, `Map`, `Set`, `BigInt`, `Json`, `Regex`, `StringBuilder`, `Ref`, common traits, `println`, `panic`, `fail`, debug helpers, and assertions.
- Practical meaning: many names are intentionally available without explicit import, so avoid redundant qualification unless clarity requires it.

## `string`

Summarized from real `moonbitlang/core` package docs and code structure:

- the package covers creation, iteration, Unicode handling, views, conversion, regex, and parsing bridges
- string iteration is Unicode-character aware
- string views are first-class and intended for efficient substring work
- regex support is integrated into the package surface

Practical meaning:

- when reviewing string code, check whether the operation is code-unit oriented or character oriented
- prefer views before allocating substrings
- prefer package regex APIs over custom ad hoc scanners unless performance or semantics demand otherwise

## `json`

Summarized from real `moonbitlang/core` package docs and code structure:

- package scope includes parse/validate, object and array navigation, typed conversion, stringify options, replacers, parse errors, and snapshot-friendly inspection
- error reporting includes JSON path information

Practical meaning:

- prefer typed conversion and path-rich failures over manual tree-walking when schema expectations are stable
- prefer `json_inspect` or json-based snapshots for nested outputs

## `argparse`

Summarized from real `moonbitlang/core` package docs and code structure:

- the package is declarative and intentionally small/predictable
- help rendering and failure snapshots are part of the intended workflow
- value precedence is explicitly `argv > env > default_values`
- global flags and subcommand context are supported

Practical meaning:

- cover parse failures with snapshot tests, not just success paths
- lean on README patterns for help text expectations and option shape

## `test`

Summarized from real `moonbitlang/core` package docs and code structure:

- package includes equality assertions, identity assertions, explicit failures, buffered output, snapshots, and organization guidance
- snapshot workflows are central, not incidental

Practical meaning:

- use the test package as a structured output mechanism, not only a bag of assertions
- when changing visible formatting or diagnostics, snapshots are likely the canonical validation surface

## Repository-Wide Structural Facts

Repository-wide facts commonly seen in `moonbitlang/core`:

- each public package lives in its own directory with `moon.pkg`
- many packages include `README.mbt.md`, tests, and `pkg.generated.mbti`
- package names are short and responsibility-oriented
- there are specialized internal subpackages under some public packages, for example regex internals under `string/internal/...`

Practical meaning:

- before introducing a new package or helper area, inspect nearby directories for an existing home
- when evaluating public API moves, check whether a public facade already exists
