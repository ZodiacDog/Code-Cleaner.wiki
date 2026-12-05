# Changelog

The full history, with every release note, is [CHANGELOG.md](https://github.com/ZodiacDog/Code-Cleaner/blob/main/CHANGELOG.md). This page is a short index. The latest **release** is **[v1.4.0](https://github.com/ZodiacDog/Code-Cleaner/releases/tag/v1.4.0)** (December 4, 2026).

## Unreleased (on `main`, not in the v1.4.0 tag)

From [CHANGELOG.md](https://github.com/ZodiacDog/Code-Cleaner/blob/main/CHANGELOG.md#unreleased):

- **Python taint tracking now follows calls one level deep within a file** ([#1](https://github.com/ZodiacDog/Code-Cleaner/issues/1), [#8](https://github.com/ZodiacDog/Code-Cleaner/pull/8); thanks [@Rahul-pamula](https://github.com/Rahul-pamula)). Deeper call chains, cross-file calls and the other languages remain intra-procedural. See [[Taint Tracking]].
- Packaging: removed the dead Python 3.9 pins from the `[treesitter]` extra ([#5](https://github.com/ZodiacDog/Code-Cleaner/issues/5), [#7](https://github.com/ZodiacDog/Code-Cleaner/pull/7); thanks [@Rahul-pamula](https://github.com/Rahul-pamula)).

## v1.4.0 (December 4, 2026)

SCRAWL users can write, check, compile and run SCRAWL with Code Cleaner. The core still has no third-party dependencies.

- Built-in ROSETTA v1.4 compiler (pure-Python port of SCRAWL v1.4.0).
- The SCRAWL analyzer follows SCRAWL v1.4 (labels, raw form, updated rules and metrics).
- Optional `rosetta` integration: when the tool is on `PATH`, `analyze` also runs `rosetta check`.
- New commands: `code-cleaner scrawl check|compile|run|toolchain`.
- Docs: [Using SCRAWL with Code Cleaner](https://github.com/ZodiacDog/Code-Cleaner/blob/main/docs/languages/scrawl/USING_SCRAWL.md).

Details: [CHANGELOG.md — v1.4.0](https://github.com/ZodiacDog/Code-Cleaner/blob/main/CHANGELOG.md#v140-december-4-2026). See [[SCRAWL]].

## v1.3.0 (December 4, 2026)

New language: SCRAWL, including the canonical readable forms `consensus.vote(...)` and `lex.call(...)`, the `.scrawl` extension, and the Rosetta Stone (full SCRAWL and Darmok). Details: [CHANGELOG.md — v1.3.0](https://github.com/ZodiacDog/Code-Cleaner/blob/main/CHANGELOG.md#v130-december-4-2026).

## v1.2.1 (November 28, 2026)

No analyzer changes from v1.2.0. Python 3.10+ is required; CI, contact email, repository links, the before/after demo, and packaging were updated. Details: [CHANGELOG.md — v1.2.1](https://github.com/ZodiacDog/Code-Cleaner/blob/main/CHANGELOG.md#v121-november-28-2026).

## v1.2.0 and earlier

v1.2.0 added tree-sitter, taint tracking, AI-mistake checks, the AI fix loop, the CLI, and JSON/SARIF output, and the project was released as a public Apache-2.0 repository. v1.1 was a fix release after the v1.0 review. See [CHANGELOG.md](https://github.com/ZodiacDog/Code-Cleaner/blob/main/CHANGELOG.md) and [docs/history/](https://github.com/ZodiacDog/Code-Cleaner/tree/main/docs/history).

Releases: [github.com/ZodiacDog/Code-Cleaner/releases](https://github.com/ZodiacDog/Code-Cleaner/releases).
