---
type: Reference
title: Projects to watch
description: Working projects that check code or limit what agents can do, inside today's languages and tools.
tags:
- observatory
- proof
- effects
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-25T13:00:00Z'
stale_after: '2027-03-25T00:00:00Z'
sources:
- id: kani-ase-2026
  resource: https://cdn.amazon.science/05/be/d3a0c9c241e1b6ffbf5b2e6eddb4/scipub-approval152129-47347564-kani-a-model-checker-for-rust.pdf
  title: 'Kani: A Model Checker for Rust (Delmas et al., ASE 2026)'
- id: aws-verus
  resource: https://wpnews.pro/news/formally-verifying-authorization-decisions-with-verus
  title: Formally verifying authorization decisions with Verus (copy of an Amazon Science article of 10 December 2026)
- id: pdd-kit
  resource: https://alphasignal.ai/news/microsoft-s-pdd-kit-makes-formal-math-proofs-a-gate-for-ai-rust-code
  title: Microsoft's PDD Kit Makes Formal Math Proofs a Gate for AI Rust Code (AlphaSignal, October 2026)
- id: verification-tools
  resource: https://pasqualepillitteri.it/en/news/44078/formal-software-verification-tools-compared
  title: Formal software verification tools compared (December 2026)
- id: agentcore-policy
  resource: https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy-getting-started.html
  title: Getting started with Policy in AgentCore (AWS documentation)
- id: agent-sandboxes
  resource: https://openchamber.dev/blog/claude-code-hooks-permissions-sandbox/
  title: Claude Code Hooks, Permissions and Sandbox Compared (OpenChamber, December 2026)
- id: sandbox-escapes
  resource: https://novee.security/blog/breaking-ai-agent-sandboxes/
  title: Breaking Claude Code, Gemini CLI and Codex Sandboxes (Novee, 2026)
- id: tacit
  resource: https://arxiv.org/abs/2603.00991
  title: Tracking Capabilities for Safer Agents (EPFL, 2026)
- id: care
  resource: https://pith.science/paper/2607.21642
  title: 'CARE: Pre-Execution Command Verification for Shell-Executing LLM Agents (review page, 2026)'
- id: dryrun
  resource: https://github.com/HMAKT99/DryRun
  title: DryRun, GitHub repository
---

# Projects to watch

## Claim

Proof already runs in production without a change of language, mostly on Rust. Control of effects also exists, but it blocks actions instead of predicting them. No widely used tool found here does both.

## Shortlist

| Project | Why watch it | What would matter next |
| --- | --- | --- |
| **Verus**, with Microsoft's PDD Kit | Proofs on Rust in production at AWS, and a kit that ties them to agents | Results from the PDD Kit outside Microsoft |
| **Cedar**, with AgentCore Policy | Fixed rules that allow or refuse each tool call | Use outside AWS |
| **Agent sandboxes** | The first limit on effects that many developers meet | Protection switched on by default everywhere |

## Proofs

- **Verus (Rust).** AWS links its production authorization engine to a formal model with machine-checked proofs. The article does not say that agents wrote them.[^aws-verus]
- **PDD Kit.** Microsoft Research and GitHub Next turn a plan into a specification, then check agent-written Rust with Verus. Research preview, without published results.[^pdd-kit]
- **Kani (Rust).** Its checks run on every code change in Firecracker, s2n-quic, Hifitime and the campaign on the Rust standard library, with more than 16,000 checks in the last one. Without contracts, its guarantees stop at a size limit. On Hifitime, an AI assistant drafted the contracts, and Kani rejected the three faulty ones.[^kani-ase-2026]
- **Lean, with Aeneas for Rust.** Microsoft uses them for cryptography.[^verification-tools]
- See also [Rattle](../languages/rattle.md) and [AlphaProof Code](../scenarios/07-retrofitted-proofs.md).

## Effects

- **Cedar and AgentCore Policy.** Decisions are deterministic and taken outside the agent's code.[^agentcore-policy]
- **Sandboxes of coding agents.** Codex isolates commands and cuts the network by default. Claude Code, Gemini CLI and GitHub Copilot ship with the sandbox off.[^agent-sandboxes] Researchers have shown ways around several of them.[^sandbox-escapes]
- **TACIT (research, Scala 3).** Types track what an agent's program may touch.[^tacit] It bounds effects. It does not predict an exact result.
- **CARE and DryRun (early).** The first examines a command before it runs,[^care] the second rehearses it on a disposable copy.[^dryrun]

## Objections

- Proofs are concentrated on Rust. TypeScript and Python were not searched separately.
- Activity and popularity could not be read from GitHub, so this list rests on documented use, not on stars.
- Apart from Kani, entries rely on secondary pages or extracts.
- Claude Code is made by Anthropic, as is the model that wrote this note.

## Related

- [Signal map](../scenarios/signal-map.md)
- [Scenario 7: retrofitted proofs](../scenarios/07-retrofitted-proofs.md)
- [The review ceiling](../concepts/review-ceiling.md)

[^kani-ase-2026]: Kani: A Model Checker for Rust (Delmas et al., ASE 2026)
[^aws-verus]: Formally verifying authorization decisions with Verus (copy of an Amazon Science article of 10 December 2026)
[^pdd-kit]: Microsoft's PDD Kit Makes Formal Math Proofs a Gate for AI Rust Code (AlphaSignal, October 2026)
[^verification-tools]: Formal software verification tools compared (December 2026)
[^agentcore-policy]: Getting started with Policy in AgentCore (AWS documentation)
[^agent-sandboxes]: Claude Code Hooks, Permissions and Sandbox Compared (OpenChamber, December 2026)
[^sandbox-escapes]: Breaking Claude Code, Gemini CLI and Codex Sandboxes (Novee, 2026)
[^tacit]: Tracking Capabilities for Safer Agents (EPFL, 2026)
[^care]: CARE: Pre-Execution Command Verification for Shell-Executing LLM Agents (review page, 2026)
[^dryrun]: DryRun, GitHub repository
