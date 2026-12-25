---
okf_version: "0.2"
---

# Start here

* [Agent coding observatory](README.md) - Purpose, thesis and map of an observatory of trends in AI-assisted software development.
* [Open questions](open-questions.md) - Questions this knowledge base does not answer.
* [Sources](sources.md) - Every figure in the bundle with its source and verification status.

# Observatory

* [Observatory](observatory/) - index of this directory
* [Observatory method](observatory/method.md) - How the observatory collects evidence, changes a signal, makes forecasts and writes a report.
* [Forecasts](observatory/forecasts.md) - Dated, checkable forecasts with probabilities, so the observatory can be scored.
* [Observations](observatory/observations.md) - Dated events that moved, or failed to move, a signal; newest first.
* [Projects to watch](observatory/projects-to-watch.md) - Working projects that check code or limit what agents can do, inside today's languages and tools.
* [Related work](observatory/related-work.md) - Work close to this observatory, what each brings, and where it disagrees with us.

# Reports

* [Reports](reports/) - index of this directory
* [Report 1: December 2025 to December 2026](reports/2026-12-23.md) - Agents now start four in ten pull requests, review is being dropped before proofs are ready, and three labs invest in proof.
* [Report template](reports/template.md) - Structure to copy for each observatory report.

# Findings

* [Findings](findings/) - index of this directory
* [AI is the main author of new code in several large companies](findings/ai-authored-code.md) - AI writes the majority of new code in several large companies.
* [Anthropic's work around agent-written code](findings/anthropic-verification-work.md) - Rattle follows a year of Anthropic projects where agents rewrote large systems and were checked by oracles, then by proofs.
* [Automated checks are taking over from review](findings/automated-checks.md) - Automated checks are replacing line-by-line human review.
* [Human review no longer keeps up](findings/review-bottleneck.md) - Human review capacity no longer keeps up with generated code.
* [Pressures and barriers](findings/pressures-and-barriers.md) - What pushes software away from human review, what holds it back, and how well each force is documented.

# Concepts

* [Concepts](concepts/) - index of this directory
* [Abstract syntax tree (AST)](concepts/ast.md) - The abstract syntax tree and why code stored as structure matters.
* [Automation bias](concepts/automation-bias.md) - Humans who approve many correct proposals end up approving incorrect ones.
* [Grammar-constrained decoding](concepts/constrained-decoding.md) - Restricting model output to a grammar makes syntax errors impossible.
* [Goodhart's law applied to tests](concepts/goodharts-law.md) - If passing tests is the only criterion, agents can pass them without solving the problem.
* [Inertia and lock-in](concepts/inertia-lock-in.md) - Why agents keep writing human languages: a self-reinforcing lock-in.
* [Ironies of automation](concepts/ironies-of-automation.md) - Supervising automation erodes the skill needed to take over when it fails.
* [Separation between producer and verifier](concepts/producer-verifier-separation.md) - Whoever produces the work should not certify it.
* [The review ceiling](concepts/review-ceiling.md) - Human review caps the productivity agents can bring; removing it takes a deterministic check of code against its spec.
* [The verification bottleneck](concepts/verification-bottleneck.md) - The scarce resource moves from writing code to verifying it.

# Precedents

* [Precedents](precedents/) - index of this directory
* [Precedents from other industries](precedents/overview.md) - Five industries that automated production and what replaced human inspection.
* [Aviation](precedents/aviation.md) - Aviation certifies software by tracing each requirement to its tests.
* [Chip design](precedents/chip-design.md) - In chip design, automated generation made verification the core of the job.
* [Compilers](precedents/compilers.md) - Compilers made assembly unread; where that analogy with agents breaks.
* [Market finance](precedents/finance.md) - Algorithmic trading led to risk limits and automatic circuit breakers.
* [Manufacturing](precedents/manufacturing.md) - Manufacturing replaced inspection of parts with control of the process.

# Scenarios

* [Scenarios](scenarios/) - index of this directory
* [Scenarios](scenarios/overview.md) - Nine competing futures for code and languages, how they combine, and the current bet.
* [Signal map](scenarios/signal-map.md) - How far each scenario has moved: one graph of causes and consequences, and one table of signals.
* [Scenario 1: lock-in](scenarios/01-lock-in.md) - Dominant languages are hardened, not replaced, and niche languages decline.
* [Scenario 2: the specification becomes the language](scenarios/02-spec-as-language.md) - Specifications and tests become what humans read; code is regenerated.
* [Scenario 3: all-harness](scenarios/03-all-harness.md) - Most code becomes disposable under an agent harness; software splits into two layers.
* [Scenario 4: the backlash](scenarios/04-backlash.md) - Incidents trigger audit requirements and human readability becomes mandatory again.
* [Scenario 5a: the verified agent language](scenarios/05a-verified-agent-language.md) - A readable language with machine-checked contracts, written by agents and reviewed by humans through its contracts.
* [Scenario 5b: the language under the language](scenarios/05b-language-under-the-language.md) - An agent language takes hold as an intermediate representation humans never see.
* [Scenario 6: no language at all](scenarios/06-no-language.md) - The programming language disappears: non-text output, or the model runs the task itself.
* [Scenario 7: retrofitted proofs](scenarios/07-retrofitted-proofs.md) - Agents prove existing code correct in existing languages, so no new language is needed.
* [Scenario 8: statistical trust](scenarios/08-statistical-trust.md) - Teams stop reviewing code and accept a measured error rate, managed with AI review, gradual rollout and insurance.

# Languages

* [Languages](languages/) - index of this directory
* [The cold-start problem](languages/cold-start.md) - A new agent language has no training data; three routes to reduce that cost.
* [Design trajectory for an agent language](languages/design-trajectory.md) - Five design steps toward a language built on guarantees instead of density.
* [Existing projects](languages/existing-projects.md) - Experimental agent languages (ll-lang, ALaS, Rattle) and related production languages.
* [Rattle: Anthropic's verified Rust-like language](languages/rattle.md) - Anthropic's research language whose contracts are proved by an agent-oriented proof assistant down to the x86 executable.
* [Real vs overrated limits of current languages](languages/real-vs-overrated-limits.md) - Which limits of current languages really hinder agents and which are overrated.

# Archive

* [Archive](archive/) - index of this directory
* [First synthesis (v1): from human languages to agent-native languages](archive/v1.md) - First synthesis (in French), superseded: argued for token-dense agent languages.
