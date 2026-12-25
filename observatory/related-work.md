---
type: Reference
title: Related work
description: Work close to this observatory, what each brings, and where it disagrees with us.
tags:
- observatory
- literature
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-25T13:00:00Z'
sources:
- id: treude-2026
  resource: https://arxiv.org/pdf/2612.01434
  title: Software Engineering After Human Comprehension? Review the Checks Instead of Code (Treude, 2026)
- id: monperrus-2026
  resource: https://arxiv.org/pdf/2606.13175
  title: 'The End of Code Review: Coding Agents Supersede Human Inspection (Monperrus, June 2026)'
- id: schneider-2026
  resource: https://raskell.io/articles/what-programming-languages-become-when-ai-writes-the-code/
  title: The Last Programming Language Might Not Be for Humans (Schneider, April 2026)
- id: se-2030
  resource: https://dl.acm.org/doi/full/10.1145/3731559
  title: A 2030 Roadmap for Software Engineering (ACM TOSEM, 2025)
- id: predictions-tracker
  resource: https://github.com/vandontduong/ai-predictions-tracker
  title: AI Predictions Tracker, GitHub repository
- id: ai2027-tracker
  resource: https://ai2027tracker.com/
  title: AI 2027 Tracker
---

# Related work

## Claim

The central idea of this observatory, that people should review evidence instead of code, is not new. What was not found elsewhere is the combination: competing scenarios, forces tied to signals, and scored forecasts about software development.

This rests on a few searches, so it does not prove that nothing similar exists.

## Closest

| Work | What we share | Where it differs |
| --- | --- | --- |
| Treude, *Review the Checks Instead of Code*[^treude-2026] | Review does not scale; chip design, compilers and Bainbridge as precedents | A position essay, without measurements or economic forces. Proposes "review by exception" |
| Monperrus, *The End of Code Review*[^monperrus-2026] | Mandatory human review is a dead end | Goes further: agents can meet every goal of review |
| Schneider, on languages[^schneider-2026] | Several futures, up to no language at all | One timeline, not rival branches. Bets on Haskell. Ignores training data |

## Wider

- **Research roadmaps**, such as *A 2030 Roadmap for Software Engineering*:[^se-2030] broad agendas from researchers.
- **Forecast trackers**, such as the AI Predictions Tracker[^predictions-tracker] and the AI 2027 Tracker:[^ai2027-tracker] dated predictions, mostly on what AI can do, not on how teams work.

## What challenges us

- **Monperrus** would remove the human sooner than our scenarios suggest. He relies on agents judging agents, which our note on [producer and verifier](../concepts/producer-verifier-separation.md) questions.
- **Treude** keeps people on specifications, checks and permissions. That is close to scenario 2, but he does not claim that code is regenerated from specifications.
- **Schneider** sees declarative languages winning. No signal here tests that.

## To do

- Read in full Monperrus and the 2030 roadmap, known here from extracts.
- Look for work in other languages than English.

## Related

- [Observatory method](method.md)
- [Scenarios overview](../scenarios/overview.md)

[^treude-2026]: Software Engineering After Human Comprehension? Review the Checks Instead of Code (Treude, 2026)
[^monperrus-2026]: The End of Code Review: Coding Agents Supersede Human Inspection (Monperrus, June 2026)
[^schneider-2026]: The Last Programming Language Might Not Be for Humans (Schneider, April 2026)
[^se-2030]: A 2030 Roadmap for Software Engineering (ACM TOSEM, 2025)
[^predictions-tracker]: AI Predictions Tracker, GitHub repository
[^ai2027-tracker]: AI 2027 Tracker
