---
type: Scenario
title: 'Scenario 8: statistical trust'
description: Teams stop reviewing code and accept a measured error rate, managed with AI review, gradual rollout and insurance.
tags:
- scenarios
- risk
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T19:30:00Z'
sources:
- id: chen-stratton-2026
  resource: https://fion.ac/jellyfish.pdf
  title: 'Artificial Intelligence in the Firm: Bottlenecks in Software Production (Chen and Stratton, Harvard, version of 16 December 2026)'
- id: stepto-insurance
  resource: https://stepto.net/blog/ai-insurance-exclusions-software-liability-tech-eo-2026
  title: AI Insurance Exclusions and Software Liability (Stepto, October 2026)
---

# Scenario 8: statistical trust

## Claim

Nobody proves anything. Teams stop reading code and accept a known error rate, as other industries do. AI reviewers, gradual rollout, quick rollback and insurance keep the cost of failures below the cost of review.

## What it looks like

- An AI reviewer comments on every change, and people look only at the risky ones.
- Releases reach a few users first and are withdrawn automatically when indicators degrade.
- Quality is steered with incident rates, as in [manufacturing](../precedents/manufacturing.md).

## Why it is plausible

It is the cheapest way through the [review ceiling](../concepts/review-ceiling.md). It needs neither a specification nor a new language, and most software can tolerate some failures.

## Signals to watch

- AI review replaces human review on a large share of changes. Today 79.1% of firms have used it, on 10.8% of pull requests.[^chen-stratton-2026]
- Unreviewed merges rise while incident rates stay flat.
- Insurers price the risk of generated code instead of excluding it. Some currently exclude or cap it.[^stepto-insurance]

State of these signals: [signal map](signal-map.md).

## Evidence so far

In 200 public repositories, two thirds of agent changes were merged without human review, with no clear difference in later fixes. See the [first report](../reports/2026-12-23.md), which also gives the limits of that study.

## Objections

- An AI reviewer may share the blind spots of the AI author. See [producer-verifier separation](../concepts/producer-verifier-separation.md).
- Averages hide rare, severe failures, and attackers look for exactly those.
- It does not suit code whose failures cannot be undone.

## Related

- [Scenario 4: the backlash](04-backlash.md), which this one triggers if it fails
- [Finance](../precedents/finance.md): circuit breakers

[^chen-stratton-2026]: Artificial Intelligence in the Firm: Bottlenecks in Software Production (Chen and Stratton, Harvard, version of 16 December 2026)
[^stepto-insurance]: AI Insurance Exclusions and Software Liability (Stepto, October 2026)
