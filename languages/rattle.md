---
type: Reference
title: 'Rattle: Anthropic''s verified Rust-like language'
description: Anthropic's research language whose contracts are proved by an agent-oriented proof assistant down to the x86 executable.
tags:
- languages
- formal-verification
- anthropic
status: draft
generated:
  by: claude/claude-opus-5-5
  at: '2026-12-19T23:15:00Z'
sources:
- id: agentlanguages-rattle
  resource: https://agentlanguages.dev/languages/rattle/
  title: Rattle (agentlanguages.dev, December 2026)
- id: superpowerdaily-rattle
  resource: https://superpowerdaily.com/posts/anthropic-releases-rattle-a-language-for-proving-software-meets-its-requirements
  title: Anthropic releases Rattle, a language for proving software meets its requirements (Superpower Daily, December 2026)
- id: cellcog-rattle
  resource: https://cellcog.ai/blog/anthropic-rattle-language/
  title: 'Anthropic''s Rattle: A Language for Proven AI Code (CellCog, December 2026)'
- id: hackernoon-rattle
  resource: https://hackernoon.com/rattle-vs-rust-anthropics-new-programming-language-proves-code-correct-down-to-the-x86-bytes
  title: 'Rattle vs. Rust: Anthropic''s New Programming Language Proves Code Correct Down to the x86 Bytes (HackerNoon, December 2026)'
---

# Rattle: Anthropic's verified Rust-like language

## Claim

Rattle is the first language published by a model vendor that is designed for code written mostly by agents. It bets entirely on guarantees: contracts proved by a proof assistant, down to the bytes of the executable. It is a research preview, not a production tool.

The primary source, the README of the `anthropics/rattle` repository, has not been read for this note. Everything below comes from secondary write-ups published within two days of the release.

## What it is

- **Released 17 December 2026** under Apache-2.0, as a single commit, without an announcement from Anthropic's accounts.[^agentlanguages-rattle][^cellcog-rattle]
- **Three components in one repository**: the Rattle compiler and standard library; AnTT, a dependently typed proof assistant in which contracts and proofs are written; and a formal model of x86 processors and Linux processes, written in Lean and AnTT.[^hackernoon-rattle]
- **Rust syntax and features**: structs, enums, traits, generics, closures, `async`, `unsafe`. Types are linear by default.[^agentlanguages-rattle]
- **Run-time checks become proof obligations**: integer overflow and out-of-bounds indexing must be ruled out by proof. `#[total]` proves a function terminates without panicking; lock levels on mutexes can prove the absence of deadlock.[^agentlanguages-rattle]
- **A Rust dialect**: ordinary Rust files get a memory-safety proof, often with no contracts, and can call Rattle code.[^agentlanguages-rattle]
- **Self-hosted compiler** with an optimizing backend that must prove, step by step, that it preserves the program's meaning down to the x86-64 Linux executable.[^agentlanguages-rattle]

## What is proven and what is assumed

| Proven | Assumed or trusted |
| --- | --- |
| Contracts and proofs, checked by AnTT | The front end, from source to the intermediate representation (MIR); the source language has no formal semantics |
| Meaning preserved by the backend down to the binary | AnTT itself, which is unverified and built with the Rust toolchain |
| Memory safety of code in the Rust dialect | The x86 and Linux models: their match with real hardware is tested, not proved |
| Termination, when requested | Contracts of C functions, taken as axioms |

Stack and heap overflow cannot be ruled out yet, and liveness, timing and side channels are out of scope. Both Rattle and AnTT have known holes, and the project asks not to be used in production. It is not maintained and accepts no contributions.[^superpowerdaily-rattle]

## How agents use it

- The repository ships two Agent Skills, one for Rattle and one for AnTT, and an `AGENTS.md` that points agents to the right one.[^agentlanguages-rattle]
- The intended loop: write the specification, code and contracts; run the incremental checker after each edit; close the open goals one at a time. The skill expects twenty or more runs.[^agentlanguages-rattle]
- **The skill forbids weakening a contract or adding an axiom to make a proof pass**, unless the user asks.[^agentlanguages-rattle]
- Routine proofs are discharged by the compiler; open goals are printed with the facts known at that point.[^agentlanguages-rattle]

## How it maps to this base

| Note | What Rattle does with it |
| --- | --- |
| [Design trajectory](design-trajectory.md), step 2 | Proven contracts in a systems language. No effect system is described. |
| [Verification bottleneck](../concepts/verification-bottleneck.md) | Its threat model: a reviewer reads only contracts and specifications, AnTT checks the rest.[^agentlanguages-rattle] |
| [Scenario 2](../scenarios/02-spec-as-language.md) | A formal version of it: what humans read is the contract. |
| [Goodhart's law](../concepts/goodharts-law.md) | Addressed in the skill: no weakening of contracts, no axioms. |
| [Producer-verifier separation](../concepts/producer-verifier-separation.md) | The agent writes, AnTT judges, with no run-time fallback. |
| [Cold start](cold-start.md) | The strict-profile route: start from Rust, which models know well. |
| [Scenario 5](../scenarios/05-language-under-the-language.md) | Its main signal is observed, in an unexpected form: a readable language, not a hidden representation. |
| [Real vs overrated limits](real-vs-overrated-limits.md) | Nothing about token density: it confirms the reversal of [v1](../archive/v1.md). |

## Objections

- **Proofs only cover what the specification says.** A developer who reported parser bugs two days after release pointed out that nothing proves a specification says what its authors meant.[^cellcog-rattle] This is the weak point of [scenario 2](../scenarios/02-spec-as-language.md), applied to formal methods.
- **Can humans read the contracts?** The threat model rests on a human reading contracts, yet Anthropic lists their readability as an open question.[^cellcog-rattle]
- **Unverified front end.** The step from source to MIR is trusted, and it reportedly miscompiles some programs.[^agentlanguages-rattle]
- **Performance and speed claims are preliminary or targets.** The verified zlib is reported 1.5 times faster than libdeflate on a preliminary benchmark; debug builds ten times faster than Rust and incremental builds under 100 ms are goals, not measurements.[^superpowerdaily-rattle]
- **Hard to try.** x86-64 Linux only, Bazel build, four to six hours to build the compiler from source on 12 cores.[^agentlanguages-rattle]

## Related

- [Anthropic's work around agent-written code](../findings/anthropic-verification-work.md): the projects that preceded Rattle
- [Existing projects](existing-projects.md)
- [Constrained decoding](../concepts/constrained-decoding.md): syntactic validity versus proven semantics
- [Open questions](../open-questions.md)

[^agentlanguages-rattle]: Rattle (agentlanguages.dev, December 2026)
[^cellcog-rattle]: Anthropic's Rattle: A Language for Proven AI Code (CellCog, December 2026)
[^hackernoon-rattle]: Rattle vs. Rust: Anthropic's New Programming Language Proves Code Correct Down to the x86 Bytes (HackerNoon, December 2026)
[^superpowerdaily-rattle]: Anthropic releases Rattle, a language for proving software meets its requirements (Superpower Daily, December 2026)
