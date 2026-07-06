# MoonBit Core Engineering Navigation

## Purpose

Use this file as the master index for MoonBit work that must stay grounded in:

- official MoonBit language/toolchain docs
- the real `moonbitlang/core` package layout and idioms

## Level 1 Index

### Language model

- `10-language-index.md` — high-level routing for syntax and semantics
- `11-language-fundamentals.md` — literals, containers, patterns, loops, strings, views
- `14-syntax-structure.md` — common declaration skeletons and syntax templates
- `15-common-pitfalls.md` — what MoonBit authors and agents often get wrong
- `16-idiomatic-moonbit.md` — what tends to be more MoonBit-like and maintainable
- `12-language-abstractions.md` — methods, traits, operator overloading, packages, visibility
- `13-language-runtime-and-quality.md` — errors, tests, async, verification

### Core repository map

- `20-core-index.md` — which package family to inspect
- `21-core-package-atlas.md` — categorized import-path atlas for `moonbitlang/core`
- `22-core-package-notes.md` — specific package notes from `prelude`, `string`, `json`, `argparse`, `test`

### Toolchain and validation

- `30-toolchain-index.md` — `moon` commands, validation order, module/package inspection
- `31-doc-links.md` — official docs, API docs, and common reference entry points
- `32-where-to-look-next.md` — escalation path when the current file is not enough

## Fast Routing By Task

### "How do I write this in MoonBit?"

Read:

1. `10-language-index.md`
2. `14-syntax-structure.md`
3. `15-common-pitfalls.md`
4. `16-idiomatic-moonbit.md`
5. the matching leaf file under `11/12/13`

### "Which core package should I use?"

Read:

1. `20-core-index.md`
2. `21-core-package-atlas.md`
3. the target package documentation or source in the active `moonbitlang/core` checkout available to the agent

### "How does this package behave in practice?"

Read:

1. `22-core-package-notes.md`
2. target package source and tests

### "How should I validate or regenerate interfaces?"

Read:

1. `30-toolchain-index.md`

### "Where is the official doc page for this topic?"

Read:

1. `31-doc-links.md`

### "I still do not know where to look next"

Read:

1. `32-where-to-look-next.md`

## Source Anchors Used To Build This Skill

- docs: `docs.moonbitlang.cn` language and toolchain pages
- repo facts distilled from a real `moonbitlang/core` checkout, including package directories, `README.mbt.md`, tests, and generated `.mbti`

If the current environment's `moonbitlang/core` reality diverges from this summary, trust the current environment.
