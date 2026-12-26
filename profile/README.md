# NEXA — CODE BEYOND

NEXA is a small, fast native language with a declarative UI. No type annotations, no semicolons, no interpreter: the compiler emits native machine code for x86-64 Linux, ARM Linux, Windows x86-64, Intel Mac, and Apple Silicon Mac. It is fast to build (a hello-world program compiles in about 30 ms) and fast to run — `fib(30)` takes 15 ms, 11× faster than Python on the same machine (measured; see [nexa-demo](https://github.com/NEXA-New-Language/nexa-demo)).

## Ecosystem

| Project | What it is |
| ------- | ---------- |
| [nexa](https://github.com/NEXA-New-Language/nexa) | The compiler — v2.0.0, five native targets; the command is `ilico` |
| [nexa-packages](https://github.com/NEXA-New-Language/nexa-packages) | 18 official pure-NEXA packages in one monorepo (math, strings, arrays, random, easing, vec, color, date, noise, collections, format, csv, config, stats, geometry, pathfind, units, validate), installed via the curated [index](https://github.com/NEXA-New-Language/nexa-index) — `ilico add arrays` |
| [NEXA Studio](https://github.com/NEXA-New-Language/NEXA-Studio) | The IDE — editor, check, run, terminal, Ollama copilot |
| [Ncode](https://github.com/NEXA-New-Language/Ncode) | AI translator between NEXA and other languages (local Ollama, code never leaves your machine) |
| [nexa-demo](https://github.com/NEXA-New-Language/nexa-demo) | Eight programs that prove what NEXA can do, with measured benchmarks |
| [NEXA-org](https://github.com/NEXA-New-Language/NEXA-org) | Documentation — language spec, targets, benchmarks, UI |
| [NEXA-Grammar.doc](https://github.com/NEXA-New-Language/NEXA-Grammar.doc) | The grammar, taught step by step |
| [Website](https://nexa-new-language.github.io/) | The official site |

## Downloads

The compiler ships for all five targets in its own releases; **[NEXA Ecosystem releases](https://github.com/NEXA-New-Language/.github/releases)** bundle the compiler with NEXA Studio and Ncode for Linux. Built by GitHub Actions ([ecosystem-release.yml](.github/workflows/ecosystem-release.yml)).

Per-project releases: [nexa](https://github.com/NEXA-New-Language/nexa/releases) · [NEXA Studio](https://github.com/NEXA-New-Language/NEXA-Studio/releases) · [Ncode](https://github.com/NEXA-New-Language/Ncode/releases)

## Quick start

Download the compiler for your platform from the [ecosystem release](https://github.com/NEXA-New-Language/.github/releases) (or the [ilico release](https://github.com/NEXA-New-Language/nexa/releases/tag/v2.0.0)), then:

```sh
ilico new hello
cd hello
ilico run
```

> v2.0.0 renames the command: `nexa` is now `ilico`, and `nexa.toml` / `nexa.lock` are now `ilico.toml` / `ilico.lock` — rename those files; the old names are not read. The language is still NEXA and source files are still `.nexa`.

```nexa
let name = "NEXA"
print("Hello " + name)
```

New to the language? Start with the [documentation](https://github.com/NEXA-New-Language/NEXA-org) and the [grammar](https://github.com/NEXA-New-Language/NEXA-Grammar.doc). Want proof first? Run the [demos](https://github.com/NEXA-New-Language/nexa-demo).
