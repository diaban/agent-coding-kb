---
type: Finding
title: Anthropic's work around agent-written code
description: Rattle follows a year of Anthropic projects where agents rewrote large systems and were checked by oracles, then by proofs.
tags:
- anthropic
- verification
- case-study
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:30:00Z'
stale_after: '2027-06-19T00:00:00Z'
sources:
- id: anthropic-ccc
  resource: https://www.anthropic.com/engineering/building-c-compiler
  title: Building a C compiler with a team of parallel Claudes (Anthropic, February 2026)
- id: bun-in-rust
  resource: https://bun.com/blog/bun-in-rust
  title: Rewriting Bun in Rust (Bun, July 2026)
- id: willison-bun-rust
  resource: https://simonwillison.net/tags/jarred-sumner
  title: Simon Willison on the Rust port of Bun in Claude Code (July 2026)
- id: register-bun-rust
  resource: https://www.theregister.com/a/5270743
  title: Zig creator calls Bun's Claude Rust rewrite 'unreviewed slop' (The Register, July 2026)
- id: aiweekly-bun-rust
  resource: https://aiweekly.co/alerts/bun-rewrites-960k-lines-of-zig-to-rust-using-claude
  title: Bun Rewrites 960K Lines of Zig to Rust Using Claude (AI Weekly, 2026)
- id: pragmatic-anthropic
  resource: https://newsletter.pragmaticengineer.com/p/how-anthropic-builds-software-in
  title: How Anthropic builds software (The Pragmatic Engineer, November 2026)
- id: x-rattle-trending
  resource: https://x.com/i/trending/2133962584076460340
  title: Anthropic Releases Rattle, a Verified Rust-Like Language Down to x86 Bytes (X trending summary, December 2026)
- id: rattle-readme
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md
  title: Rattle README (Anthropic, December 2026)
- id: antt-readme
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/README.md
  title: AnTT README (Anthropic, December 2026)
- id: antt-mathlib
  resource: https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/antt/mathlib/README.md
  title: Mathlib and the Generalized Riemann Hypothesis in AnTT (Anthropic, December 2026)
---

# Anthropic's work around agent-written code

## Claim

[Rattle](../languages/rattle.md) is not an isolated release. Over 2026, Anthropic repeatedly had agents rewrite large systems, and each time the question was the same: how to know the result is correct without reading it. The answer moved from **oracles** (an existing implementation or test suite that the new code must match) to **proofs**. Rattle is the visible end of that line, and the size of what it ships suggests a larger body of internal work than has been published.

The second sentence is an inference from public material, not something Anthropic has stated.

## Evidence

| Date | Project | How correctness was established |
| --- | --- | --- |
| Feb 2026 | **Claude's C Compiler**: 16 agents, nearly 2,000 sessions, about $20,000 of API use, a 100,000-line compiler that builds Linux 6.9 on three architectures[^anthropic-ccc] | GCC as an oracle: files compiled by GCC and by the new compiler were mixed, so a working kernel located the faulty files[^anthropic-ccc] |
| May–Jul 2026 | **Bun ported from Zig to Rust** by its creator, now an Anthropic employee, mostly with a pre-release Claude model[^bun-in-rust]; 11 days, about $165,000 at API prices[^register-bun-rust] | Bun's TypeScript test suite served as a conformance suite[^willison-bun-rust]; the port reportedly kept 13,044 `unsafe` blocks (secondary figure)[^aiweekly-bun-rust] |
| 2026 (reported Nov) | **Messages API rewritten from Python to Rust** in about five months by engineers new to Rust | Shadowing: the Rust service ran beside the Python one until responses matched. Engineers looked closely at only about 20% of the generated code.[^pragmatic-anthropic] |
| Dec 2026 | **Rattle, AnTT and an x86/Linux model** released together[^rattle-readme] | Machine-checked proofs, down to the executable |

Three facts point to a larger program behind Rattle:

- **Scale of the release.** The repository holds a self-hosted compiler with a verified backend, a new proof assistant, and a model of x86 that boots Linux on four processors.[^rattle-readme]
- **AnTT is used beyond Rattle.** It holds a translation of nearly all of Lean's Mathlib, over 230,000 theorems, and an existing Lean proof of the Generalized Riemann Hypothesis, translated into 1.4 GB of proof terms.[^antt-mathlib] That proof has not been peer-reviewed.[^rattle-readme] AnTT is described as designed for large projects of mostly agent-authored code.[^antt-readme]
- **The motivation matches the earlier projects.** Every rewrite above hit the limit of oracle-based checking: an oracle only exists when an older implementation does.

## Objections

- **Small team, no roadmap.** One of the creators presented Rattle as the work of three people.[^x-rattle-trending] The project is unmaintained and was published without an announcement. That fits a research artifact as well as a strategic program.
- **A small team building this much is itself the point.** If three people with agents produced a verified compiler, a proof assistant and a processor model, that supports the [verification bottleneck](../concepts/verification-bottleneck.md) thesis more than it reveals a hidden program. Both readings are compatible.
- **Rust is not proof.** The Bun port shows the opposite tension: fast agent rewrites into Rust leave a long tail of unchecked `unsafe` code.[^aiweekly-bun-rust] Whether Rattle's Rust dialect is meant to verify such code is speculation.
- **Vendor-reported figures.** Costs, durations and review shares come from Anthropic or its engineers, relayed by the press. None has been checked here.

## Related

- [Rattle](../languages/rattle.md)
- [Automated checks take over](automated-checks.md): oracles and test suites as acceptance criteria
- [Compilers](../precedents/compilers.md): the C compiler as a test of the analogy
- [Scenario 5a: the verified agent language](../scenarios/05a-verified-agent-language.md)

[^anthropic-ccc]: Building a C compiler with a team of parallel Claudes (Anthropic, February 2026)
[^bun-in-rust]: Rewriting Bun in Rust (Bun, July 2026)
[^willison-bun-rust]: Simon Willison on the Rust port of Bun in Claude Code (July 2026)
[^register-bun-rust]: Zig creator calls Bun's Claude Rust rewrite 'unreviewed slop' (The Register, July 2026)
[^aiweekly-bun-rust]: Bun Rewrites 960K Lines of Zig to Rust Using Claude (AI Weekly, 2026)
[^pragmatic-anthropic]: How Anthropic builds software (The Pragmatic Engineer, November 2026)
[^x-rattle-trending]: Anthropic Releases Rattle, a Verified Rust-Like Language Down to x86 Bytes (X trending summary, December 2026)
[^rattle-readme]: Rattle README (Anthropic, December 2026)
[^antt-readme]: AnTT README (Anthropic, December 2026)
[^antt-mathlib]: Mathlib and the Generalized Riemann Hypothesis in AnTT (Anthropic, December 2026)
