---
type: Method
title: Observatory method
description: How the observatory collects evidence, changes a signal, makes forecasts and writes a report.
tags:
- observatory
- method
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T19:50:00Z'
---

# Observatory method

## Purpose

Anticipate how AI changes the way software is written, checked and governed. The output is a report on demand, at regular intervals, that says what moved, what did not, and what to expect next.

## What is watched

- The [signals](../scenarios/signal-map.md) attached to the nine scenarios.
- The [pressures and barriers](../findings/pressures-and-barriers.md) behind them.
- Anything that fits none of these. A development with no place on the map is the most useful kind: it may call for a new scenario.

## Producing a report

1. **Set the window.** From the date of the last report to today. For the first one, the last twelve months.
2. **Search each signal**, starting with those marked `?` and those whose evidence is oldest. Look for evidence against each one too.
3. **Search outside the map**: new languages and tools, incidents, regulation, studies, hiring, costs. Cover several vendors and countries, not only the usual ones.
4. **Open the primary source** of every figure used. A search extract is not enough.
5. **Log** each event in [observations](observations.md), including those that contradict the base.
6. **Update** the signal map, then the notes it affects, then [sources](../sources.md).
7. **Settle** the [forecasts](forecasts.md) that are due and revise the others, keeping the old value.
8. **Write** the report from the [template](../reports/template.md) as `reports/YYYY-MM-DD.md`. Add it to the indexes and the log.
9. **Review** it by looking for the strongest reason it could be wrong.

## Readers

A report is written first for the owner of this observatory, and may be published on a blog. So it must stand on its own: no unexplained jargon, every claim sourced, and its limits stated. A blog version is a shorter text drawn from the report, on request. It keeps the grades or says in words how sure we are.

## Grading evidence

| Grade | Meaning |
| --- | --- |
| A | Independent measurement, primary source read |
| B | Primary source read, but the author has an interest in the result |
| C | Secondary source, or an extract only |
| D | Opinion or anecdote |

A signal becomes `●` with grade A or B evidence. Grade C alone gives `◐` at most. Grade D changes nothing. Signals set before this rule are to be regraded in the first report.

## Rules

- **A published report is never rewritten.** Corrections go in the next one.
- **No forecast without a date, a probability and a way to settle it.**
- **"Looked for and not found" is a result.** It is logged like the others.
- **Rankings change with an argument**, not each time a symbol moves.

## Known biases

- The base started from one question, languages for agents, and may miss trends that lie elsewhere.
- It has looked at Anthropic and Google more than at others, and at English-language sources almost only.
- It is written largely by Claude, a model made by Anthropic. Claims about Anthropic deserve extra checking.

## Related

- [Scenarios overview](../scenarios/overview.md)
- [Open questions](../open-questions.md)
