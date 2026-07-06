---
name: moonbit-core-engineering
description: Grounded MoonBit engineering guidance for language semantics, package layout, core standard-library usage, tests, async, verification, and moon toolchain workflows. Use when Codex needs to read, write, review, refactor, or validate MoonBit `.mbt` / `.mbti` / `moon.mod` / `moon.pkg` code, especially against the real `moonbitlang/core` package structure or official MoonBit documentation.
---

# MoonBit Core Engineering

Use this skill to work on MoonBit code with two sources of truth kept in sync:

- official MoonBit docs semantics
- actual `moonbitlang/core` repository structure and package idioms

Prefer repository facts when naming, package layout, public API shape, tests, and README examples matter. Prefer docs when syntax, semantics, visibility, trait rules, async model, or proof model matter.

## Immediate Workflow

1. Find the module root via `moon.mod`.
2. Find the package root via the nearest `moon.pkg`.
3. Read the package `README.mbt.md` and `pkg.generated.mbti` before changing public APIs.
4. Route to the smallest relevant reference file below.
5. Edit package-locally unless a public API move is intentional.
6. Validate with the tight loop in `references/30-toolchain-index.md`.

## Routing

Read `references/00-navigation.md` first when the task spans multiple areas.

### Language and syntax

- fundamentals, literals, pattern matching, loops, strings, arrays:
  `references/10-language-index.md`
  `references/11-language-fundamentals.md`
- declaration skeletons and common syntax shapes:
  `references/14-syntax-structure.md`
- common mistakes and failure patterns:
  `references/15-common-pitfalls.md`
- idiomatic MoonBit design and style:
  `references/16-idiomatic-moonbit.md`
- methods, traits, operator overloading, package boundaries, visibility:
  `references/12-language-abstractions.md`
- errors, tests, async, formal verification:
  `references/13-language-runtime-and-quality.md`

### Core standard library and real package layout

- package map and import-path atlas:
  `references/20-core-index.md`
  `references/21-core-package-atlas.md`
- package-specific summarized notes for `moonbitlang/core`:
  `references/22-core-package-notes.md`

### Toolchain and validation

- `moon` commands, validation order, package/module inspection:
  `references/30-toolchain-index.md`
- official docs and common external links:
  `references/31-doc-links.md`
- escalation and next-place-to-look routing:
  `references/32-where-to-look-next.md`

## Working Rules

- Treat directories with `moon.pkg` as packages. Files are organizational only.
- Prefer many small cohesive `.mbt` files inside a package over one large file.
- Do not invent file-based namespaces.
- Prefer existing core idioms before introducing new APIs or helper patterns.
- Prefer `README.mbt.md` examples for package usage and `pkg.generated.mbti` for public surface checks.
- Keep deprecated APIs in `deprecated.mbt` when matching the core repo style.
- When docs and local code appear to differ, state the difference and follow the user task's target repository reality.

## Core Decision Heuristics

### If the task is about syntax or semantics

Start from:

- `references/11-language-fundamentals.md`
- `references/14-syntax-structure.md`
- `references/15-common-pitfalls.md`
- `references/16-idiomatic-moonbit.md`
- `references/12-language-abstractions.md`
- `references/13-language-runtime-and-quality.md`

### If the task is about which core package to use

Start from:

- `references/20-core-index.md`
- `references/21-core-package-atlas.md`

Then inspect the matching package in the active `moonbitlang/core` checkout, package mirror, or API/docs source available in the current environment.

### If the task is about tests, docs, or examples

Read in this order:

1. target package `README.mbt.md`
2. target package `*_test.mbt` / `*_wbtest.mbt`
3. `references/13-language-runtime-and-quality.md`
4. `references/30-toolchain-index.md`

### If the task is failing in a confusing way

Read in this order:

1. `references/15-common-pitfalls.md`
2. `references/32-where-to-look-next.md`
3. `references/31-doc-links.md`

### If the task changes public API

- inspect `pkg.generated.mbti` before editing
- update code
- run `moon info`
- review whether the `.mbti` diff is intended

## Validation Minimum

Unless the task explicitly says otherwise, prefer this loop:

1. `moon check`
2. targeted `moon test`
3. `moon fmt`
4. `moon info` for public API review

Use `moon test --update` only when behavior intentionally changes snapshot output.

## Boundaries This Skill Assumes

- MoonBit package layout is the unit of organization.
- `prelude` names are implicitly available; builtin names are not imported from packages.
- dot-method resolution and trait coherence are package-sensitive.
- async support is runtime-backed and currently strongest on `native`.
- formal verification is experimental and has a separate proof model.

## Reference Inventory

- `references/00-navigation.md`
- `references/10-language-index.md`
- `references/11-language-fundamentals.md`
- `references/14-syntax-structure.md`
- `references/15-common-pitfalls.md`
- `references/16-idiomatic-moonbit.md`
- `references/12-language-abstractions.md`
- `references/13-language-runtime-and-quality.md`
- `references/20-core-index.md`
- `references/21-core-package-atlas.md`
- `references/22-core-package-notes.md`
- `references/30-toolchain-index.md`
- `references/31-doc-links.md`
- `references/32-where-to-look-next.md`
