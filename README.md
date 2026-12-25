---
type: Overview
title: Agent coding observatory
description: Purpose, thesis and map of an observatory of trends in AI-assisted software development.
tags:
- overview
status: draft
generated:
  by: claude/claude-fable-5-2
  at: '2026-11-10T19:50:00Z'
---

# Agent coding observatory

An observatory of how AI changes the way software is written, checked and governed. It follows a set of signals, compares possible futures, and produces reports that help anticipate the next changes.

- **What is moving now:** the [signal map](scenarios/signal-map.md)
- **What we expect:** the [forecasts](observatory/forecasts.md), dated and scored
- **What happened:** the [observations](observatory/observations.md)
- **How it works:** the [method](observatory/method.md)
- **Reports:** [all reports](reports/index.md); the latest is [Report 1](reports/2026-12-23.md)

## Thesis

Code is less and less read by humans, yet agents keep writing it in languages designed to be read by humans. That gap is held in place by inertia: community, ecosystems, and above all the training data that makes models best at the most popular languages.

This observatory asks what that tension produces over time, and which thresholds ("singularities") it could cross: stricter versions of today's languages, specifications replacing code as the thing humans read, an all-harness world of disposable code, a language built for agents, or no language at all.

Two positions structure the notes:

1. **The scarce resource is verification, not writing.** When producing code costs almost nothing, what limits a team is the human attention needed to establish that the code is correct. See [verification bottleneck](concepts/verification-bottleneck.md).
2. **A language for agents will be judged on guarantees, not token density.** The first version of this work argued the opposite; see [what changed since v1](#what-changed-since-v1).

## Map

| Folder | What it holds |
| --- | --- |
| [observatory/](observatory/index.md) | The method, observations, forecasts, projects to watch and related work |
| [reports/](reports/index.md) | Dated reports, and the template they follow |
| [findings/](findings/index.md) | What the numbers say today: share of AI-written code, the review bottleneck, the shift to automated checks |
| [concepts/](concepts/index.md) | The ideas the argument rests on |
| [precedents/](precedents/overview.md) | Industries that automated production before software did |
| [scenarios/](scenarios/overview.md) | Nine possible futures, with a [signal map](scenarios/signal-map.md) showing how far each has moved |
| [languages/](languages/index.md) | What actually limits agents in current languages, existing projects, the cold-start problem |
| [open-questions.md](open-questions.md) | What this base does not answer |
| [sources.md](sources.md) | Every figure, its source, and whether it has been checked |
| [archive/v1.md](archive/v1.md) | The first synthesis (in French), body unchanged, marked `deprecated` |

## Format

This repository is an [Open Knowledge Format](https://github.com/GoogleCloudPlatform/open-knowledge-format) (OKF) v0.2 bundle: plain markdown files with YAML frontmatter, readable by people and by agents.

- Every note is a concept with a `type`, `title`, `description` and `tags`.
- [index.md](index.md) lists the whole bundle; each folder has its own `index.md`. [log.md](log.md) records changes.
- `sources` in the frontmatter lists what a note relies on, and footnotes in the body point to those entries.
- `generated` says who wrote the note. No note carries a `verified` field yet, which in OKF means **unverified**. All notes are `status: draft`.
- Findings carry a `stale_after` date, because their figures age quickly.

## How to read a note

Each note follows the same template:

- **Claim**: the point in one or two sentences.
- **Evidence**: what supports it, with links to [sources.md](sources.md).
- **Objections**: what weakens it or remains unproven.
- **Related**: neighbouring notes.

## Status of the content

- The oldest figures come from the second synthesis document (November 2026), mostly through one secondary compilation, and have **not** been checked against primary sources. Several added in December 2026 were read in the primary source by Claude. No person has checked any. [sources.md](sources.md) tracks the status of each.
- Scenarios and their ranking are judgments, not forecasts. Forecasts are kept [apart](observatory/forecasts.md), with a date and a probability.
- Dates attached to future stages are estimates.

## What changed since v1

The [first synthesis](archive/v1.md) argued that human-readable languages impose a "token tax" on models and that languages would evolve toward maximum density, ending in direct generation of syntax trees.

The current position keeps the question and reverses the answer:

| | v1 | Now |
| --- | --- | --- |
| Scarce resource | The context window | Human attention spent on verification |
| What makes a good agent language | Density per token | Verifiable guarantees |
| Driver of change | Technical (tokenization) | Economic (cost of review) |
| Precondition | None | Nobody reads the code any more |

What v1 got wrong, and one idea from it worth keeping, are covered in [real vs overrated limits](languages/real-vs-overrated-limits.md) and [constrained decoding](concepts/constrained-decoding.md).
