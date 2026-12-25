---
type: Scenario
title: 'Scenario 7: retrofitted proofs'
description: Agents prove existing code correct in existing languages, so no new language is needed.
tags:
- scenarios
- formal-verification
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T19:30:00Z'
sources:
- id: alphaproof-code
  resource: https://google-deepmind.github.io/code-verification/
  title: 'AlphaProof Code: Verifying Signal''s Security at the Machine-Code Level (Google DeepMind, November 2026)'
---

# Scenario 7: retrofitted proofs

## Claim

Guarantees arrive without a new language. Agents prove properties of code that already exists, in the language it is already written in. The lock on current languages survives because it absorbs what would have broken it.

## What it looks like

In November 2026, Google DeepMind published proofs of key security properties of libsignal, the Rust library behind the Signal protocol. The library's code was not modified. The proofs are about the compiled program, so neither the Rust source nor the compiler has to be trusted.[^alphaproof-code]

- Agents wrote about 6 million lines of proof. People approved the specifications.
- What people have to trust is about 20,000 lines of specifications and 8,000 lines describing the processor.
- The specifications were tested against two old bugs and 46 deliberate mutations. All 31 that were in scope were caught.[^alphaproof-code]

## Why it matters

- It applies to existing code, which every other scenario leaves aside.
- It needs no migration, so its cost of adoption is lower than that of [scenario 5a](05a-verified-agent-language.md).
- **The ceiling moves to the specification.** Reading 20,000 lines of formal specification is still human review, and few people can do it.

## Signals to watch

- A vendor proves properties of existing production code.
- Proofs are kept up to date as the code changes.
- A team outside an AI lab does it on its own code.

State of these signals: [signal map](signal-map.md).

## Objections

- **A proof can be about the wrong thing.** In one project, the proved code was not the code that ran. See the [first report](../reports/2026-12-23.md).
- The DeepMind case concerns a protocol whose security was already well studied. AWS proofs exist too ([projects to watch](../observatory/projects-to-watch.md)), but it is not known whether agents wrote them. Most software has no such specification.
- The verified program is a small command-line wrapper around the library. Results carry over to the phone apps only if those behave the same way.[^alphaproof-code]
- Group messaging, several devices and threads are not covered.[^alphaproof-code]
- Human effort and cost were not found in the part of the page that was read.

## Related

- [Scenario 1: lock-in](01-lock-in.md)
- [Scenario 2: the specification becomes the language](02-spec-as-language.md)
- [The review ceiling](../concepts/review-ceiling.md)

[^alphaproof-code]: AlphaProof Code: Verifying Signal's Security at the Machine-Code Level (Google DeepMind, November 2026)
