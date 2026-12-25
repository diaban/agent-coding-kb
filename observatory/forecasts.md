---
type: Forecast
title: Forecasts
description: Dated, checkable forecasts with probabilities, so the observatory can be scored.
tags:
- observatory
- forecasts
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T19:50:00Z'
stale_after: '2027-06-30T00:00:00Z'
---

# Forecasts

These are Claude's judgments, first set on 22 December 2026 and revised on 23 December with the [first report](../reports/2026-12-23.md). They are not calculations. They exist to be proved right or wrong. A probability of 10% means the event is expected not to happen, and should happen about once in ten such forecasts.

| Id | Forecast | Due | Probability | Signal | How to settle it |
| --- | --- | --- | --- | --- | --- |
| P1 | A second AI model vendor releases a language with machine-checked contracts | 2027-06-30 | 10% | 5a.2 | Public repository or announcement |
| P2 | Agents prove properties of another widely used existing program, not libsignal | 2027-06-30 | 75% (22 December: 65%) | 7.1 | Published proofs that can be checked |
| P3 | A named organization states that a component proved by agents runs in production | 2027-12-31 | 50% (22 December: 45%) | 5a.3, 7.3 | Statement by the organization |
| P4 | A study of at least 500 firms finds resolved work up more than 25% with agents | 2027-06-30 | 15% | 1.4 | Published study or new version |
| P5 | AI review appears on more than 25% of pull requests in a study of many firms | 2027-06-30 | 35% | 8.1 | Published study or new version |
| P6 | A US or EU rule explicitly requires a person to review AI-generated code | 2027-12-31 | 20% (22 December: 10%) | 4.2 | Text of the rule |
| P7 | Rattle gets a new public release or becomes maintained | 2027-12-31 | 30% | 5a.1 | Its repository |
| P8 | A study across several companies finds no clear benefit of human review on agent changes | 2027-12-31 | 30% | 8.2 | Published study |
| P9 | GitHub reports more than 55% of pull requests started by agents | 2027-12-31 | 75% | 2.4 | GitHub publication |
| P10 | A public incident involves code presented as proved | 2027-12-31 | 35% | 7.3 | Public account of the incident |

For P3, the AWS proofs known in December 2026 do not settle it: AWS does not say that agents wrote them.

For P6, guidance that creates no obligation does not count: the New York letter of May 2026 does not settle it.

## Settled

None yet.

## Scoring

When a forecast is due, record the outcome (1 or 0) and the squared gap between it and the probability. The average is the Brier score: 0 is perfect, and always answering 50% gives 0.25. With so few forecasts, a score says little before several reports.

When a probability changes before the due date, add the new value and its date. Do not erase the old one.
