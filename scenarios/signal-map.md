---
type: Overview
title: Signal map
description: 'How far each scenario has moved: one graph of causes and consequences, and one table of signals.'
tags:
- scenarios
- signals
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:30:00Z'
stale_after: '2027-03-22T00:00:00Z'
---

# Signal map

As of 22 December 2026, scenarios 2 and 5a have confirmed signals, 1 and 4 have partial ones, and nothing has been assessed for 3, 5b and 6.

## The map

```mermaid
flowchart TB
  F0(["Investors expect productivity gains"])
  F1(["Models know the popular languages best"])
  F2(["Human review caps the gains"])
  F3(["Review gets skipped, incidents rise"])
  S1["<b>1 Lock-in</b><br/>◐ ? ? ?"]
  S5A["<b>5a Verified agent language</b><br/>● ? ○ ?"]
  S4["<b>4 Backlash</b><br/>◐ ?"]
  S3["<b>3 All-harness</b><br/>? ?"]
  S2["<b>2 Spec as language</b><br/>● ● ? ◐"]
  S5B["<b>5b Language under the language</b><br/>?"]
  S6["<b>6 No language</b><br/>?"]
  F0 --> F2
  F0 --> F3
  F0 --> S3
  F0 -->|"holds while gains last"| S1
  F1 --> S1
  F2 --> S5A
  F2 --> S2
  F3 --> S4
  S1 -->|"familiar syntax helps"| S5A
  S4 -->|"if auditors accept proofs"| S5A
  S5A -->|"humans read contracts"| S2
  S1 --x|"no training data"| S5B
  S4 --x|"readable code required"| S5B
  S4 --x|"readable code required"| S6
  S3 --x|"one-off code"| S5A
  S3 --x|"one-off code"| S5B
  F2 --x|"when gains stall"| S1
  classDef force fill:#ffffff,stroke:#555555,color:#1f1f1f
  classDef seen fill:#1a7f4b,stroke:#0f5132,color:#ffffff
  classDef part fill:#f2b84b,stroke:#8a5a00,color:#1f1f1f
  classDef unk fill:#e6e6e6,stroke:#777777,color:#1f1f1f
  class F0,F1,F2,F3 force
  class S2,S5A seen
  class S1,S4 part
  class S3,S5B,S6 unk
  linkStyle 8,9,10 stroke:#1a7f4b,stroke-width:3px
  linkStyle 11,12,13,14,15,16 stroke:#b3392f,stroke-width:2px
```

**Reading it.** White: a pressure. Boxes: scenarios, with one symbol per signal, in the order of the table below. Green arrow: helps. Red line ending in a cross: undercuts.

| Symbol | Meaning | Box colour |
| --- | --- | --- |
| ● | Observed | Green if at least one signal is observed |
| ◐ | Partial: a single case, or a figure not checked | Amber if the best signal is partial |
| ○ | Looked at, not observed | |
| ? | Not assessed: nobody has looked yet | Grey if nothing better |

Colour shows that something moved, **not how likely the scenario is**. The likelihood ranking is in the [overview](overview.md).

## The signals

| Id | Signal | State | Evidence so far | What would change it |
| --- | --- | --- | --- | --- |
| 1.1 | Projects leave smaller languages for mainstream ones | ◐ | Bun moved from Zig to Rust ([finding](../findings/anthropic-verification-work.md)); one case | Several independent cases |
| 1.2 | A few languages take a growing share of generated code | ? | None | A measured share, repeated over time |
| 1.3 | Strict language profiles written for agents spread | ? | None | A widely used profile |
| 1.4 | Productivity still improves without leaving current languages | ? | No trend established; the METR results point both ways ([finding](../findings/review-bottleneck.md)) | Repeated measures of delivery time, with review included |
| 2.1 | "Done" means that checks pass | ● | Described at Stripe ([finding](../findings/automated-checks.md)); secondary source | Teams going back to full review |
| 2.2 | Large rewrites handed to agents | ● | C compiler, Bun, Messages API ([finding](../findings/anthropic-verification-work.md)); all from Anthropic | The same outside AI companies |
| 2.3 | Specs are versioned and code is regenerated from them | ? | None | A team that documents doing it |
| 2.4 | Teams drop line-by-line review and say what replaces it | ◐ | About 20% of generated code reviewed closely in the Messages API rewrite, checked against the old service ([finding](../findings/anthropic-verification-work.md)); one case | Several teams, with incident figures |
| 3.1 | Tasks solved by code that is never committed | ? | None | A measured share |
| 3.2 | Agents turn their own traces into durable code | ? | None | A product that does it |
| 4.1 | Incidents per pull request rise | ◐ | +243% reported by Faros ([finding](../findings/review-bottleneck.md)); unchecked, no baseline | The original study |
| 4.2 | Contracts or rules require audit or human review | ? | None | A first clause or regulation |
| 5a.1 | A model vendor releases a verified language | ● | [Rattle](../languages/rattle.md), December 2026; unmaintained research preview | |
| 5a.2 | A second vendor follows | ? | None | A comparable release |
| 5a.3 | A verified component of this kind runs in production | ○ | Rattle's authors advise against production use | A named deployment |
| 5a.4 | Each model generation proves noticeably more | ? | None | One proof benchmark run on successive models |
| 5b.1 | A vendor ships a format humans are not meant to read | ? | None | A published format |
| 6.1 | Agents are as reliable without text as with it | ? | None | A comparative study |

## The consequences

- **The lock is conditional.** The pressure for productivity keeps [scenario 1](01-lock-in.md) in place while current languages still deliver gains, and turns against it when they stall. Signal 1.4 is therefore the one to watch for a tipping point.
- **One pressure, three outlets.** The expectation of productivity pushes against [human review](../concepts/review-ceiling.md). It can lead to proofs (2 and 5a), to disposable code (3), or to skipped review and incidents (4). The last is the cheapest in the short term. No source here measures this pressure.
- **5a feeds 2.** If contracts are what humans review, a verified language is a formal version of the specification as language.
- **1 helps 5a and hurts 5b.** A verified language can borrow familiar syntax. A hidden format cannot, and has no training data.
- **4 could go either way.** If auditors accept proofs, it helps 5a. If they demand code a person can read, it hurts 5b and 6.
- **3 undercuts 5a and 5b.** Code that runs once justifies neither a proof nor a dedicated language.

These links are reasoned arguments, not measurements.

## Objections

- **Attention bias.** 5a and 2 look most advanced partly because Anthropic's projects are what this base looked at most closely. Eleven of the eighteen signals have not been assessed.
- **Counting is not weighing.** One observed signal can matter more than three others.

## Keeping it up to date

1. Change the signal's row, with a dated piece of evidence.
2. Change the symbol in the scenario's box in the graph, and its class (`seen`, `part` or `unk`) if the colour changes.
3. Update the sentence at the top and add a line to the [log](../log.md).

Change the ranking in the [overview](overview.md) only when a signal changes the argument, not each time a symbol moves.

## Related

- [Scenarios overview](overview.md)
- [Open questions](../open-questions.md)
