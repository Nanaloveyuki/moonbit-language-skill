# Toolchain and Validation Index

## Core Commands

- `moon check` — fastest correctness loop
- `moon test` — run tests
- `moon test --update` — update snapshots intentionally
- `moon fmt` — format source
- `moon info` — regenerate and review public `.mbti`
- `moon run` — run main package or single file
- `moon build` — build artifacts
- `moon ide doc <symbol>` — query symbol docs and existing APIs
- `moon ide outline` — inspect package/module symbol structure
- `moon ide peek-def` — jump to definitions semantically
- `moon ide find-references` — find symbol usages
- `moon explain` — explain diagnostics and attributes

## Validation Order

Use this default order unless the repository or user says otherwise:

1. `moon check`
2. targeted `moon test`
3. `moon fmt`
4. `moon info`

Why this order:

- fail fast on typing/import/signature issues
- then prove behavior on the smallest relevant test surface
- then normalize formatting
- then inspect public API changes explicitly

## Repository Inspection Pattern

1. read `moon.mod`
2. read target `moon.pkg`
3. read `README.mbt.md` if present
4. inspect `pkg.generated.mbti` if API-sensitive
5. inspect nearby tests

## Command Surface From Docs

The official docs describe `moon` subcommands including:

- `new`, `build`, `check`, `run`, `test`, `clean`, `fmt`, `doc`, `info`, `bench`
- dependency and publish commands like `add`, `remove`, `install`, `tree`, `publish`, `package`, `update`
- quality support like `coverage`

## Problem-First Command Routing

### "I need to know what API already exists"

- `moon ide doc <symbol>`
- `moon ide outline`
- `moon ide peek-def`

### "I need to know who uses this symbol"

- `moon ide find-references`

### "I need to understand this compiler warning or attribute"

- `moon explain --diagnostic`
- `moon explain --diagnostic <id-or-name>`
- `moon explain --attribute`
- `moon explain --attribute <name>`

### "I need fast compile feedback"

- `moon check`
- then targeted `moon test`
- then `moon info` if API-sensitive

## Practical Review Rules

- if a task edits only implementation, `.mbti` should usually remain stable
- if `.mbti` changes unexpectedly, stop and inspect the public surface change
- if a package uses snapshot tests, prefer updating snapshots only after confirming behavior is intentionally changed
- if a task is package-local, validate package-locally before broad module-wide runs when possible
- if a symbol or idiom is unfamiliar, query existing APIs before inventing a new one
