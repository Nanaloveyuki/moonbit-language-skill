# Runtime, Quality, Async, and Proofs

## Error Handling

- Errors are typed and raised with `raise`.
- `Error` is the catch-all umbrella, not the ideal first choice for domain APIs.
- Use concrete error types where callers benefit from matching.
- `noraise` means the function must not raise.
- `raise?` supports error polymorphism for higher-order helpers.

## Handling Errors

- plain call inside a `raise` context propagates automatically
- `try ... catch ... noraise` is the structured recovery form
- `try!` means panic/abort on error and should stay exceptional
- result conversion is often preferable at package boundaries when callers need first-class success/failure values

## Testing Model

- inline `test` blocks are standard
- snapshot testing is a first-class workflow
- blackbox tests live in `_test.mbt`
- whitebox tests live in `_wbtest.mbt`
- `README.mbt.md` can act as executable documentation and tests

Prefer:

- `inspect` for `Show`
- `debug_inspect` for `Debug`
- `json_inspect` for nested structured data

## Async Model

- async is coroutine-based and statically tracked
- async functions are declared with `async`
- no `await` keyword exists
- async support is strongest on `native`
- structured concurrency via task groups is the central mental model

Design implications:

- do not spawn unmanaged orphan work
- treat cancellation as normal error-flow machinery
- prefer `with_task_group`-style composition when concurrency matters

## Verification Model

- formal verification is experimental and uses `moon prove`
- executable `.mbt` and proof-oriented `.mbtp` have different roles
- contracts, assertions, invariants, and proof helpers are part of a separate proof layer
- current proof reasoning uses mathematical integers, not full machine-overflow semantics

Use verification when the task explicitly targets proofs, invariants, or model-based correctness. Do not casually mix proof annotations into ordinary packages without intent.

## Quality Rules For Edits

- keep tests close to package behavior
- update snapshots only for intentional behavior changes
- review `.mbti` diffs when public APIs move
- prefer package-local minimal changes before cross-package redesign
