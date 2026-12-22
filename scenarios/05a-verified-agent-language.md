---
type: Scenario
title: 'Scenario 5a: the verified agent language'
description: A readable language with machine-checked contracts, written by agents and reviewed by humans through its contracts.
tags:
- scenarios
- agent-language
- formal-verification
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:30:00Z'
---

# Scenario 5a: the verified agent language

## Claim

A language designed for agents takes hold because it offers guarantees no mainstream language gives. It stays readable and close to a language models already know. Agents write code and proofs; humans review contracts.

This was split from scenario 5 in December 2026, after [Rattle](../languages/rattle.md) appeared in a form that scenario had not foreseen. The hidden variant is [scenario 5b](05b-language-under-the-language.md).

## What it looks like

- Syntax borrowed from a mainstream language, usually Rust.
- Contracts checked by a proof assistant or a verifier, not by tests.
- Agents close proof goals in a loop with the checker.
- Used first for small critical components: parsers, compression, cryptography, kernels.

## What it requires

- Proofs cheap enough that agents write them routinely.
- Contracts that humans can read and judge.
- A maintained toolchain, libraries and a way into existing codebases.

## Signals to watch

- A model vendor releases a verified language.
- A second vendor follows.
- A verified component runs in production.
- Each model generation proves noticeably more than the previous one.

State of these signals: [signal map](signal-map.md). The last three would suggest an acceleration. The first alone does not.

## Objections

- **Proofs may not need a new language.** Google DeepMind proved properties of existing Rust code. See [scenario 7](07-retrofitted-proofs.md).
- **Building is not adoption.** Agents may cut the cost of building a language, but ecosystems, trust and teams move at human speed.
- A strict profile of an existing language may get most of the benefit at a fraction of the cost, which favours [scenario 1](01-lock-in.md).
- Proofs only cover what the contract says. See [Goodhart's law](../concepts/goodharts-law.md).
- One-off code does not justify a proof. See [scenario 3](03-all-harness.md).

## Related

- [Rattle](../languages/rattle.md)
- [Scenario 2: the specification becomes the language](02-spec-as-language.md)
- [Cold start](../languages/cold-start.md)
