---
type: Overview
title: Scenarios
description: Nine competing futures for code and languages, how they combine, and the current bet.
tags:
- scenarios
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:30:00Z'
---

# Scenarios

Nine possible outcomes of the tension described in [inertia and lock-in](../concepts/inertia-lock-in.md): code is no longer read, yet it is still written in languages made to be read.

They are **competing branches, not steps on one line**. Some can coexist; some undercut each other. They are ordered here from most to least likely, which is a judgment, not a forecast. The numbers are fixed names, not ranks.

To see how far each one has moved, open the [signal map](signal-map.md).

| # | Scenario | What it assumes | Signal to watch |
| --- | --- | --- | --- |
| 1 | [Lock-in](01-lock-in.md) | Inertia wins | Share of a few languages in generated code |
| 8 | [Statistical trust](08-statistical-trust.md) | Failures cost less than review | Unreviewed merges rise while incidents stay flat |
| 2 | [The specification becomes the language](02-spec-as-language.md) | Humans move up a level and stop reading code | Teams that version specs and regenerate code |
| 7 | [Retrofitted proofs](07-retrofitted-proofs.md) | Agents can prove code nobody wrote for proof | Proofs kept up to date as the code changes |
| 3 | [All-harness](03-all-harness.md) | Most code becomes disposable | Share of tasks solved by code that is never committed |
| 5a | [The verified agent language](05a-verified-agent-language.md) | Proofs become cheap enough for agents to write routinely | A verified component runs in production |
| 4 | [The backlash](04-backlash.md) | Serious incidents trigger audit requirements | Contractual or regulatory clauses requiring human review |
| 5b | [The language under the language](05b-language-under-the-language.md) | A model vendor breaks the data lock-in | A vendor publishes a format humans are not meant to read |
| 6 | [No language at all](06-no-language.md) | Models work reliably outside text | Agents as reliable on non-text representations as on text |

## How they combine

They distribute by layer:

- **Durable, critical code:** scenarios 1, 2 and 7, with 5a for new critical components and 4 in regulated sectors.
- **Ordinary durable code:** scenario 8.
- **Situational code:** scenario 3.
- **Scenarios 5a, 5b and 6** depend largely on a decision by the companies that train models, not on market evolution.

## Tensions between scenarios

- If 3 wins broadly, 5a and 5b lose much of their point: nobody optimizes a language for code that runs once.
- 4 pushes languages toward more human readability, the opposite of 5b and 6. It could help 5a if auditors accept proofs.
- 2 can happen without any new programming language, which makes it compatible with 1.

## Current bet

Over five years: 1 and 2 dominate, 8 covers most ordinary code, 7 the critical code, 3 takes the long tail, and the real threshold is 2, because it changes what humans read without requiring a new programming language.

**Revised in December 2026.** Scenario 5 was ranked fifth of six. Its first signal, a language released by a model vendor, appeared about six weeks later with [Rattle](../languages/rattle.md). The scenario was split: 5b stays near the bottom. Scenarios 7 and 8 were then added after a search on pressures and barriers. 7 ranks above 5a because it needs no migration. On 23 December, 8 moved ahead of 2: see the [first report](../reports/2026-12-23.md). The dates below are unchanged, because one unmaintained research preview shows that such a language can be built, not that it will be adopted.

## Earlier framing

The second synthesis arranged these ideas as a single five-stage trajectory defined by "who verifies the code?":

1. AI as assistant (2023–2025)
2. The agent writes, the human reviews every diff (2025–2026)
3. Industrialized verification (2026–2027)
4. Unread code (around 2027–2029)
5. Native representation (open horizon)

That ordering is still useful for stages 1 to 3. Beyond that, this base treats the outcomes as branches. Note also that stage 2 is already partly outdated: the [findings](../findings/review-bottleneck.md) show reviews being skipped, so "the human reviews every diff" no longer describes current practice.
