---
type: Finding
title: Pressures and barriers
description: What pushes software away from human review, what holds it back, and how well each force is documented.
tags:
- productivity
- risk
- regulation
status: draft
generated:
  by: claude/claude-opus-5-6
  at: '2026-12-22T19:30:00Z'
stale_after: '2027-06-22T00:00:00Z'
sources:
- id: chen-stratton-2026
  resource: https://fion.ac/jellyfish.pdf
  title: 'Artificial Intelligence in the Firm: Bottlenecks in Software Production (Chen and Stratton, Harvard, version of 16 December 2026)'
- id: teneo-vision-2026
  resource: https://www.teneo.com/vision2026/scaling-ai-for-success/
  title: Vision 2026 CEO and Investor Outlook Survey (Teneo, late 2025)
- id: rand-hardening-2026
  resource: https://www.rand.org/content/dam/rand/pubs/perspectives/PEA4900/PEA4957-1/RAND_PEA4957-1.pdf
  title: Hardening Critical Infrastructure Software in an Era of Rapid AI Advancement (RAND, 2026)
- id: aisigil-liability
  resource: https://aisigil.com/ai-liability/
  title: 'AI Liability in 2026: Who Pays, and on What Evidence (AISigil, October 2026)'
- id: stepto-insurance
  resource: https://stepto.net/blog/ai-insurance-exclusions-software-liability-tech-eo-2026
  title: AI Insurance Exclusions and Software Liability (Stepto, October 2026)
- id: techrepublic-tokens
  resource: https://www.techrepublic.com/article/news-ai-agent-cloud-costs/
  title: AI Agent Cloud Costs Are Making Enterprise Budgets Harder to Predict (TechRepublic, December 2026)
---

# Pressures and barriers

## Claim

The pressure for productivity is real, and so is the limit it runs into: a large study finds that agents speed up coding while review absorbs most of the gain. Three other pressures were missing from this base: attackers, liability and the cost of tokens.

## Evidence

### What pushes

- **Investors are impatient.** 53% of institutional investors expect a return on new AI initiatives within six months, against 16% of large-company CEOs.[^teneo-vision-2026] The survey covers AI in general, not software development.
- **Review is a measured ceiling.** In 655 firms, twelve months after adopting agents, coding productivity rises by an estimated 73.7%, the time from review submission to merge rises 56.1%, and resolved issues rise 13.7%, a borderline significant result.[^chen-stratton-2026]
- **Lifting the ceiling is worth a lot.** The authors simulate output 57.8% higher by 2031 if review productivity does not improve, and up to 341.4% higher if it keeps pace with coding.[^chen-stratton-2026] These are projections, and the second is an upper bound.
- **Attackers.** RAND reports that advanced AI finds vulnerabilities faster than defenders can fix them.[^rand-hardening-2026] This makes the absence of flaws more valuable than their quick repair.
- **Liability.** Since December 2026, EU product liability covers software without proof of negligence, and a defect can be presumed if the producer does not disclose the evidence a court orders.[^aisigil-liability] That rewards keeping evidence. It does not require human review.

- **Supply from AI labs.** Anthropic, Google DeepMind and Meta all published proof work in late 2026 ([report](../reports/2026-12-23.md)), without visible demand from the market. Selling agents that can be trusted with more, and training models against an automatic checker, are plausible motives, not stated ones.
- **Old code.** Agents make some migrations affordable, as with Bun and Anthropic's API ([finding](anthropic-verification-work.md)). Few cases, all from one company.

### What holds back

- **Insurers.** Standard US general liability forms now offer exclusions for generative AI, and some insurers cap AI losses at around 10% of cyber limits.[^stepto-insurance]
- **Cost of tokens.** The same agentic task can vary up to 30 times in tokens used, and budgets are being exceeded.[^techrepublic-tokens] This weighs on disposable code and on long proof searches. It also gives compactness an economic argument that this base had set aside.
- **Scarce reviewers.** Senior engineers do 75.7% of the reviews of code written by other seniors.[^chen-stratton-2026]
- **AI review does not replace people yet.** 79.1% of firms have used it, but it appears on 10.8% of pull requests.[^chen-stratton-2026]
- **Weak specifications, trust and habits.** Reasoned from the other notes, not measured here.

## Objections

- **Not one trend.** The study compares firms before and after adoption. It does not show whether gains are now rising or falling.
- **It covers mostly medium and large established firms**, and several estimates are only marginally significant.
- **It finds no significant rise in reported bugs.** That weakens the story that skipped review leads to incidents, although the study does not measure incidents or merges without review.
- The insurance, liability and token entries rely on secondary articles. The directive itself was not read.

## Related

- [The review ceiling](../concepts/review-ceiling.md)
- [Human review no longer keeps up](review-bottleneck.md)
- [Signal map](../scenarios/signal-map.md)

[^chen-stratton-2026]: Artificial Intelligence in the Firm: Bottlenecks in Software Production (Chen and Stratton, Harvard, version of 16 December 2026)
[^teneo-vision-2026]: Vision 2026 CEO and Investor Outlook Survey (Teneo, late 2025)
[^rand-hardening-2026]: Hardening Critical Infrastructure Software in an Era of Rapid AI Advancement (RAND, 2026)
[^aisigil-liability]: AI Liability in 2026: Who Pays, and on What Evidence (AISigil, October 2026)
[^stepto-insurance]: AI Insurance Exclusions and Software Liability (Stepto, October 2026)
[^techrepublic-tokens]: AI Agent Cloud Costs Are Making Enterprise Budgets Harder to Predict (TechRepublic, December 2026)
