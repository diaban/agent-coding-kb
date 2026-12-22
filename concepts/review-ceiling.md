---
type: Concept
title: The review ceiling
description: Human review caps the productivity agents can bring; removing it takes a deterministic check of code against its spec.
tags:
- verification
- productivity
- specification
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T18:50:00Z'
---

# The review ceiling

## Claim

As long as a human has to review code during development, productivity gains from agents have a ceiling. The economic pressure to remove it is strong. Removing it safely takes a build process whose input is a specification and whose output is an artifact that a deterministic checker has accepted.

## Why there is a ceiling

This is Amdahl's law applied to a team. If review takes a fraction *r* of the cycle, making everything else instant cannot speed the cycle up more than 1/*r* times. With review at 25% of the cycle, the limit is 4 times, however good the agent. The 25% is an illustration. The ceiling itself has been measured: in 655 firms, agents raised coding productivity by an estimated 73.7% but resolved issues by only 13.7%. See [pressures and barriers](../findings/pressures-and-barriers.md).

Investors and managers who expect productivity gains therefore push against review itself. A survey documents their impatience about AI returns in general. Its link to code review is an inference.

## What a deterministic checker changes

Generation does not have to be deterministic. **Only the check does.** An agent may produce different code each time, as long as each version comes with a proof that a small, fixed checker accepts or refuses.

This answers the main break in the [compiler analogy](../precedents/compilers.md): trust moves from the tool that generates to the tool that checks. The checker does not need to find the proof, which is impossible in general. The agent finds it and the checker verifies it. [Rattle](../languages/rattle.md) works this way.

## What the language alone does not give

| Need | Why a proof of the code is not enough |
| --- | --- |
| Declared and bounded effects | The artifact must not do more than the spec allows, not only do what it asks |
| A check of the spec itself | A weak spec is easy to satisfy. Deliberately breaking the code shows whether the spec notices. DeepMind did this for [libsignal](../scenarios/07-retrofitted-proofs.md) |
| A readable difference between two specs | It becomes the thing humans review |
| Proof tied to the exact artifact | Otherwise the proof may be about another version |
| Modular, incremental checks | A check that takes hours is a new ceiling |
| Time, memory and security limits | Usually outside functional proofs |
| Canary releases and rollback | For what cannot be specified in advance |

## Objections

- **Review moves, it does not vanish.** A checker decides whether code matches the spec, not whether the spec is what was wanted. The ceiling becomes the time needed to write and judge specs.
- **The same pressure rewards shortcuts.** Skipping review costs less than proving. The [findings](../findings/review-bottleneck.md) already report more merges without review. The likely path runs through incidents before it reaches proofs.
- **Language design is not the only cause.** Review also spreads knowledge and assigns responsibility, and no checker does either.
- Much software has no spec precise enough to prove anything against.

## Related

- [Scenario 7: retrofitted proofs](../scenarios/07-retrofitted-proofs.md) and [scenario 8: statistical trust](../scenarios/08-statistical-trust.md): two ways through the ceiling
- [Verification bottleneck](verification-bottleneck.md)
- [Scenario 2: the specification becomes the language](../scenarios/02-spec-as-language.md)
- [Scenario 5a: the verified agent language](../scenarios/05a-verified-agent-language.md)
- [Signal map](../scenarios/signal-map.md)
