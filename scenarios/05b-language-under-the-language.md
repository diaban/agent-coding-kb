---
type: Scenario
title: 'Scenario 5b: the language under the language'
description: An agent language takes hold as an intermediate representation humans never see.
tags:
- scenarios
- agent-language
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:30:00Z'
---

# Scenario 5b: the language under the language

## Claim

A language for agents does take hold, but as an intermediate representation. The agent writes in it, it compiles to existing languages, and humans never see it.

## What it looks like

- Explicit effects and contracts, checked by a compiler.
- Machine-readable errors.
- Compilation to existing targets, so the ecosystem problem is avoided.

## What it requires

Someone has to break the [training-data lock-in](../concepts/inertia-lock-in.md). The plausible route is verified synthetic data: models write programs, the compiler and proofs reject the wrong ones, and training uses the rest. That requires a company that trains models to decide to do it.

## Signals to watch

- A model vendor publishes a target format that humans are not meant to read.
- Such a representation is used in production, not only in experiments.

State of these signals: [signal map](signal-map.md). [Rattle](../languages/rattle.md) does not count here: it is meant to be read, and belongs to [scenario 5a](05a-verified-agent-language.md).

## Objections

- A format nobody reads makes the specification the only thing left to review, and removes the option of reading the code when a proof or test is in doubt.
- Compiling to existing languages solves the ecosystem problem, not the training-data problem. See [cold start](../languages/cold-start.md).
- A strict profile of an existing language gets most of the benefit at a fraction of the cost, which favours [scenario 1](01-lock-in.md).
- If most code becomes disposable ([scenario 3](03-all-harness.md)), the investment is hard to justify.

## Related

- [Existing projects](../languages/existing-projects.md): ll-lang, ALaS
- [Rattle](../languages/rattle.md)
- [Anthropic's work around agent-written code](../findings/anthropic-verification-work.md)
- [Design trajectory](../languages/design-trajectory.md)
