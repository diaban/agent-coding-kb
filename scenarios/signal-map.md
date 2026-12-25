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
  at: '2026-12-25T13:00:00Z'
stale_after: '2027-03-22T00:00:00Z'
sources:
- id: vericoding-2025
  resource: https://arxiv.org/pdf/2509.22908
  title: 'A benchmark for vericoding: formally verified program synthesis (Bursuc et al., 2025)'
---

# Signal map

As of 25 December 2026, scenarios 2, 5a and 7 have confirmed signals, 1, 4 and 8 have partial ones, and nothing was observed for 3, 5b and 6. The [first report](../reports/2026-12-23.md) explains most states. Signals 7.2 and 7.3 were raised after it, with evidence it had missed.

## The map

```mermaid
flowchart TB
  F0(["Investors expect returns fast"])
  F2(["Human review caps the gains"])
  F4(["AI finds flaws faster than they are fixed"])
  F5(["Liability and insurers"])
  F6(["AI labs supply proof tools"])
  F7(["Migrations become affordable"])
  F1(["Models know popular languages best"])
  S1["<b>1 Lock-in</b><br/>◐ ◐ ? ◐"]
  S8["<b>8 Statistical trust</b><br/>◐ ◐ ○"]
  S7["<b>7 Retrofitted proofs</b><br/>● ● ●"]
  S2["<b>2 Spec as language</b><br/>◐ ● ○ ◐"]
  S3["<b>3 All-harness</b><br/>○ ?"]
  S5A["<b>5a Verified agent language</b><br/>● ○ ○ ◐"]
  S4["<b>4 Backlash</b><br/>◐ ◐"]
  S5B["<b>5b Language under the language</b><br/>○"]
  S6["<b>6 No language</b><br/>○"]
  F0 --> F2
  F0 -->|"holds while gains last"| S1
  F0 --> S3
  F1 --> S1
  F2 -->|"cheapest way out"| S8
  F2 --> S7
  F2 --> S5A
  F4 --> S7
  F5 --> S4
  F6 --> S7
  F6 --> S5A
  F7 --> S1
  S8 -->|"if it fails visibly"| S4
  S1 -->|"no migration"| S7
  S7 -->|"humans read specs"| S2
  S5A -->|"humans read contracts"| S2
  F2 --x|"when gains stall"| S1
  F4 --x|"attackers hunt rare flaws"| S8
  S7 --x|"less need to switch"| S5A
  S3 --x|"one-off code"| S5A
  S1 --x|"no training data"| S5B
  S4 --x|"readable code required"| S6
  classDef force fill:#ffffff,stroke:#555555,color:#1f1f1f
  classDef seen fill:#1a7f4b,stroke:#0f5132,color:#ffffff
  classDef part fill:#f2b84b,stroke:#8a5a00,color:#1f1f1f
  classDef unk fill:#e6e6e6,stroke:#777777,color:#1f1f1f
  class F0,F2,F4,F5,F6,F7,F1 force
  class S7,S2,S5A seen
  class S1,S8,S4 part
  class S3,S5B,S6 unk
  linkStyle 13,14,15 stroke:#1a7f4b,stroke-width:3px
  linkStyle 16,17,18,19,20,21 stroke:#b3392f,stroke-width:2px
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
| 1.2 | A few languages take a growing share of generated code | ◐ | Rust, TypeScript and Python grow fastest on GitHub and have the most AI involvement ([report](../reports/2026-12-23.md)); no share of the total given | A measured share, repeated over time |
| 1.3 | Strict language profiles written for agents spread | ? | None | A widely used profile |
| 1.4 | Productivity still improves without leaving current languages | ◐ | Resolved issues up 13.7% a year after adopting agents, borderline significant ([finding](../findings/pressures-and-barriers.md)); one study, no trend over time | Repeated measures of delivery time, with review included |
| 2.1 | "Done" means that checks pass | ◐ | Described at Stripe ([finding](../findings/automated-checks.md)) through a secondary source; regraded from ● under the [method](../observatory/method.md) | A primary source, then several teams |
| 2.2 | Large rewrites handed to agents | ● | C compiler, Bun, Messages API ([finding](../findings/anthropic-verification-work.md)); all from Anthropic | The same outside AI companies |
| 2.3 | Specs are versioned and code is regenerated from them | ○ | A study of 266 repositories reports no regeneration from specs, and 81.5% of spec files have a single commit ([report](../reports/2026-12-23.md)) | A team that documents doing it |
| 2.4 | Teams drop line-by-line review and say what replaces it | ◐ | Claude Code team: about a third of changes merged with no human review ([report](../reports/2026-12-23.md)); vendor, extract only | Several teams, with incident figures |
| 3.1 | Tasks solved by code that is never committed | ○ | Opinions found, no measurement ([report](../reports/2026-12-23.md)) | A measured share |
| 3.2 | Agents turn their own traces into durable code | ? | None | A product that does it |
| 4.1 | Incidents per pull request rise | ◐ | Conflicting: Faros reports a rise, a study of 655 firms and one of 84,589 pull requests do not show it clearly ([report](../reports/2026-12-23.md)) | A study that measures incidents directly |
| 4.2 | Contracts or rules require audit or human review | ◐ | New York's financial regulator suggests human oversight of AI-generated code, without a new obligation ([report](../reports/2026-12-23.md)) | A binding rule |
| 5a.1 | A model vendor releases a verified language | ● | [Rattle](../languages/rattle.md), December 2026; unmaintained research preview | |
| 5a.2 | A second vendor follows | ○ | Google DeepMind and Meta released proof tools for existing languages, not a language ([report](../reports/2026-12-23.md)) | A comparable release |
| 5a.3 | A verified component of this kind runs in production | ○ | Rattle's authors advise against production use | A named deployment |
| 5a.4 | Each model generation proves noticeably more | ◐ | Dafny proof success rose from 68% to 96% in about a year on one benchmark[^vericoding-2025] | Results on larger, less saturated benchmarks |
| 5b.1 | A vendor ships a format humans are not meant to read | ○ | None found among vendors ([report](../reports/2026-12-23.md)) | A published format |
| 6.1 | Agents are as reliable without text as with it | ○ | Best model: 66.5% writing executables directly, 97.5% through a compiler ([report](../reports/2026-12-23.md)) | The gap closing on larger programs |
| 7.1 | A vendor proves properties of existing production code | ● | Google DeepMind on libsignal ([scenario 7](07-retrofitted-proofs.md)); Meta released a proof tool ([report](../reports/2026-12-23.md)) |  |
| 7.2 | Proofs are kept up to date as the code changes | ● | Kani checks run on every code change in several projects, including Firecracker ([projects](../observatory/projects-to-watch.md)); bounded checks, not always full proofs | The same with full proofs written by agents |
| 7.3 | A team outside an AI lab does it on its own code | ● | AWS on its authorization engine, and several open source projects ([projects](../observatory/projects-to-watch.md)) | Adoption outside Rust |
| 8.1 | AI review replaces human review | ◐ | Used by 79.1% of firms, but on 10.8% of pull requests ([finding](../findings/pressures-and-barriers.md)) | A majority of changes |
| 8.2 | Unreviewed merges rise while incidents stay flat | ◐ | 66% of agent pull requests in 200 public repositories merged without human review, with no clear difference in later fixes ([report](../reports/2026-12-23.md)) | A study that measures incidents, in companies |
| 8.3 | Insurers price the risk of generated code | ○ | Some exclude or cap it instead ([finding](../findings/pressures-and-barriers.md)) | A policy that covers it on stated terms |

## The consequences

- **The pressure for productivity is the engine.** It holds [scenario 1](01-lock-in.md) in place while gains last, then turns against it at the [review ceiling](../concepts/review-ceiling.md). A large study now measures that ceiling.
- **Four ways through the ceiling.** Accept an error rate (8), prove existing code (7), switch to a verified language (5a), or keep code disposable (3). The first is the cheapest.
- **7 is the main rival of 5a.** If existing code can be proved, there is less reason to change language. Both feed 2, because people then review specifications.
- **Attackers separate 8 from 7.** A low average error rate does not help against someone looking for the one flaw.
- **If 8 fails visibly, 4 follows.**

These links are reasoned arguments, not measurements. The pressures themselves are documented in [pressures and barriers](../findings/pressures-and-barriers.md).

## Objections

- **Attention bias.** 2, 5a and 7 look most advanced partly because AI labs are what this base looked at most closely. Of the 24 signals, 2 have not been assessed, and many others rest on a single search.
- **Counting is not weighing.** One observed signal can matter more than three others.

## Keeping it up to date

Follow the [observatory method](../observatory/method.md), which says what evidence is enough to change a state.

1. Log the event in the [observations](../observatory/observations.md), then change the signal's row.
2. Change the symbol in the scenario's box in the graph, and its class (`seen`, `part` or `unk`) if the colour changes.
3. Update the sentence at the top and add a line to the [log](../log.md).

Change the ranking in the [overview](overview.md) only when a signal changes the argument, not each time a symbol moves.

## Related

- [Scenarios overview](overview.md)
- [Open questions](../open-questions.md)

[^vericoding-2025]: A benchmark for vericoding: formally verified program synthesis (Bursuc et al., 2025)
