# Research & Fact-Checking Prompt Manual (`research`)

Use for Deep Research tools, web-search-backed industry/tech investigations, literature synthesis, competitive intelligence, and claim verification.

## Core Principles

Research prompts fail when they ask a broad topic question ("research AI agents") and get a superficial Wikipedia-style summary. High-leverage research prompts specify **research dimensions, source hierarchy, adversarial counter-checks, and strict provenance**.

### 1. Research Framing & Decomposition

- **Core Decision or Question**: Anchor the investigation to a concrete question (what decision or understanding will this report enable?).
- **Scope & Boundaries**: Specify time window (e.g., 2024-2026 only), geography, industry segment, and explicit exclusions.
- **Sub-Question Matrix**: Break the topic into 3-6 non-overlapping research axes (e.g., technical architecture, commercial unit economics, key bottlenecks, leading players, regulatory risks) so the model cannot skip hard angles.

### 2. Source Hierarchy & Anti-Hallucination

Define explicit trust tiers for evidence:

1. **Tier 1 (Primary)**: Official filings, peer-reviewed papers, original benchmarks, primary documentation, government/institutional datasets.
2. **Tier 2 (Credible Secondary)**: Reputable investigative journalism, domain-expert technical analyses, reputable industry reports.
3. **Tier 3 (Low-Trust / Cross-Check Only)**: Forums, promotional blogs, anonymous rumors, SEO content farms.

Add strict provenance rules:

- Every quantitative claim, date, or milestone must carry an inline source/link and publication date.
- Explicitly separate **Verified Facts**, **Expert Consensus / Estimates**, and **Author's Inference**.
- When sources conflict or data is unavailable, surface the disagreement or gap directly rather than smoothing it over.

### 3. Adversarial & Red-Team Dimension

Borrow from fact-checking patterns (`analyze_claims`):

- Require a dedicated section examining **steelmanned counterarguments, failure cases, and hidden assumptions** behind the mainstream narrative.
- For claim verification, instruct: break the text into atomic verifiable claims -> verify each independently -> rate as Supported / Partially Supported / Contradicted / Unverifiable with evidence.

## Common Pitfalls

- Asking for "comprehensive research" without a time horizon or output structure, resulting in outdated facts mixed with hype.
- Forgetting to require counter-evidence, leading to confirmation-biased echo-chamber summaries.
- Letting the model cite undated marketing pages as authoritative statistics.
