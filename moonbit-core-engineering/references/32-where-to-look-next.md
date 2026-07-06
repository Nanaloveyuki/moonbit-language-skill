# Where To Look Next

Use this file when the current reference is not enough and the next best source matters.

## If The Question Is About Syntax Or Semantics

Look in this order:

1. `references/14-syntax-structure.md`
2. `references/11-language-fundamentals.md`
3. `references/12-language-abstractions.md`
4. official docs from `references/31-doc-links.md`

## If The Question Is About An Existing Core Package

Look in this order:

1. `references/20-core-index.md`
2. `references/21-core-package-atlas.md`
3. `references/22-core-package-notes.md`
4. the active package `README.mbt.md`
5. the active package tests
6. the active package `pkg.generated.mbti`

## If The Question Is About "Why Does This Not Compile?"

Look in this order:

1. `references/15-common-pitfalls.md`
2. `moon check`
3. `moon explain`
4. language docs and error-code index from `references/31-doc-links.md`

## If The Question Is About Public API Design

Look in this order:

1. `references/12-language-abstractions.md`
2. `references/16-idiomatic-moonbit.md`
3. `moon info`
4. the package `pkg.generated.mbti`

## If The Question Is About Tests Or Snapshot Behavior

Look in this order:

1. `references/13-language-runtime-and-quality.md`
2. `references/14-syntax-structure.md`
3. `references/15-common-pitfalls.md`
4. the package test files and `README.mbt.md`

## If The Question Is About Tooling Or Commands

Look in this order:

1. `references/30-toolchain-index.md`
2. toolchain links in `references/31-doc-links.md`
3. `moon --help` / subcommand help in the active environment

## If The Question Is About "What Does This Symbol / Package Already Provide?"

Look in this order:

1. `moon ide doc <symbol>`
2. `moon ide outline`
3. the nearest `README.mbt.md`
4. the nearest `pkg.generated.mbti`
5. API docs from `references/31-doc-links.md`

## If The Question Is About Async Or Verification

Look in this order:

1. `references/13-language-runtime-and-quality.md`
2. language docs links in `references/31-doc-links.md`
3. API docs for `moonbitlang/async` or verification examples

## Minimum Troubleshooting Loop

When stuck, do not keep guessing. Run this loop:

1. identify the package boundary
2. identify whether the issue is syntax, package, visibility, trait, error, or test-surface
3. run `moon check`
4. inspect the nearest README / tests / `.mbti`
5. escalate to the official docs page or error-code page
