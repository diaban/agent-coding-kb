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
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:30:00Z'
sources:
- id: rattle-readme
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md
  title: Rattle README (Anthropic, December 2026)
- id: rattle-threat-model
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md
  title: Rattle threat model (Anthropic, December 2026)
- id: rattle-guide
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md
  title: Rattle guide (Anthropic, December 2026)
- id: rattle-build
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/README.md
  title: Rattle compiler README (Anthropic, December 2026)
- id: rattle-skill
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/skills/rattle/SKILL.md
  title: Rattle agent skill (Anthropic, December 2026)
- id: antt-readme
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/README.md
  title: AnTT README (Anthropic, December 2026)
- id: cellcog-rattle
  resource: https://cellcog.ai/blog/anthropic-rattle-language/
  title: 'Anthropic''s Rattle: A Language for Proven AI Code (CellCog, December 2026)'
---

# Rattle: Anthropic's verified Rust-like language

## Claim

Rattle is a language published by a model vendor for a world where agents write most code. It bets on guarantees: contracts proved by a proof assistant, down to the bytes of the executable. It is a research preview, not a production tool.

This note is based on the repository's own documents, read at the commit of 17 December 2026. Nothing was built or run.

## What it is

- **Three components in one repository**: the Rattle language; AnTT, a proof assistant designed for projects made mostly of agent-authored code;[^antt-readme] and a formal model of x86 processors and Linux processes, in Lean and AnTT.[^rattle-readme]
- **Stated purpose**: Anthropic calls formal verification critical "when LLMs write most code", and expects smarter models to help mechanize the proofs.[^rattle-readme]
- **Run-time checks become proof obligations**: overflow and out-of-bounds indexing must be ruled out by proof. Types are linear by default.[^rattle-guide]
- **Optional stronger properties**: `#[never_panics]`, `#[total]` (terminates, no panic, no IO), and lock levels that rule out deadlock.[^rattle-guide]
- **A Rust dialect**: ordinary Rust gets a memory-safety proof, often without manual effort. In this dialect overflows still panic at run time.[^rattle-build][^rattle-guide]
- **Self-hosted compiler** whose optimizing backend is proved to preserve the program's meaning.[^rattle-readme]

## What is proven and what is assumed

| Proven | Assumed or trusted |
| --- | --- |
| No undefined behavior, for any input and thread schedule | The front end, from source to MIR; it silently miscompiles some programs |
| `main`'s contract, including no panic when stated | AnTT, whose kernel no person has read line by line |
| Termination, when the program is total | The x86 and Linux models: tested, not proved to match real systems |
| Meaning preserved by the backend, for programs without foreign code | Contracts of foreign functions, taken as axioms |

All of this is from the threat model.[^rattle-threat-model] A verified program can still abort by exhausting stack or heap, and nothing is claimed about time, memory use or side channels. The project has known holes, asks not to be used in production, is not maintained and accepts no contributions.[^rattle-readme]

## How agents use it

- The repository ships two skills, one for Rattle and one for AnTT.[^rattle-readme]
- The loop: write the specification, code and contracts; run the checker after each edit; close open goals one at a time, expecting twenty runs or more. A small crate takes seconds.[^rattle-skill]
- **A caller never sees a function's body, only its contract.** If a goal cannot be proved, the callee's `ensures` has to be strengthened.[^rattle-skill]
- **Two kinds of protection against shortcuts.** By design, proofs cannot contain holes or add their own axioms.[^rattle-threat-model] Weakening a contract is only forbidden by an instruction in the skill,[^rattle-skill] so contract changes still need review.

## How it maps to this base

| Note | What Rattle does with it |
| --- | --- |
| [Design trajectory](design-trajectory.md), step 2 | Proven contracts. Effects are partly covered: contracts can state system calls, panics and termination, each through its own mechanism. Unifying them in an effect system is an open question.[^rattle-readme] |
| [Design trajectory](design-trajectory.md), step 4 | A function-level version of verified summaries: callers reason on contracts, not bodies. |
| [Verification bottleneck](../concepts/verification-bottleneck.md) | Its aim: trust a program without reading its proofs. Contracts and specifications still have to be reviewed.[^rattle-threat-model] |
| [Scenario 2](../scenarios/02-spec-as-language.md) | A formal version of it: what humans read is the contract. |
| [Goodhart's law](../concepts/goodharts-law.md) | The proof cannot be gamed, but the contract can be too weak. |
| [Cold start](cold-start.md) | Starts from Rust, which models know well. |
| [Scenario 5a](../scenarios/05a-verified-agent-language.md) | Its first signal. |
| [Real vs overrated limits](real-vs-overrated-limits.md) | Token density is not among its goals. That is consistent with the reversal of [v1](../archive/v1.md), but does not test it. |

## Objections

- **Proofs only cover what the specification says.** The threat model lists contracts that say less than they appear to.[^rattle-threat-model] An outside developer made the same point about intent.[^cellcog-rattle]
- **Can humans read the contracts?** Anthropic lists contract legibility as an open question.[^rattle-readme]
- **Speed claims are preliminary or targets.** The verified zlib decompresses about 1.5 times as fast as libdeflate on a preliminary benchmark. Debug builds ten times faster than Rust and under 100 ms from edit to binary are goals.[^rattle-readme]
- **Hard to try.** x86-64 Linux only; four to six hours to bootstrap on 12 cores with 32 GiB of memory.[^rattle-build]
- **No evidence of adoption.** Building a language and getting it used are different problems.

## Related

- [Anthropic's work around agent-written code](../findings/anthropic-verification-work.md)
- [Signal map](../scenarios/signal-map.md)
- [Existing projects](existing-projects.md)
- [Constrained decoding](../concepts/constrained-decoding.md): syntactic validity versus proven semantics

[^rattle-readme]: Rattle README (Anthropic, December 2026)
[^rattle-threat-model]: Rattle threat model (Anthropic, December 2026)
[^rattle-guide]: Rattle guide (Anthropic, December 2026)
[^rattle-build]: Rattle compiler README (Anthropic, December 2026)
[^rattle-skill]: Rattle agent skill (Anthropic, December 2026)
[^antt-readme]: AnTT README (Anthropic, December 2026)
[^cellcog-rattle]: Anthropic's Rattle: A Language for Proven AI Code (CellCog, December 2026)
