# Academic & STEM Prompt Manual (`academic`)

Use for academic papers, literature discussions, lab reports, mathematical proofs, theoretical derivations, and rigorous engineering/science explanations.

## Core Principles

Academic prompts prioritize **epistemic honesty, logical rigor, formal notation consistency, and zero fabricated citations or data**.

### 1. Anti-Hallucination & Citation Guardrails

- **Strict Evidence Boundary**: Instruct the model to rely only on provided notes, datasets, or verified definitions. Explicitly state: `Never fabricate citations, DOIs, author names, experiment values, or theorem numbers. If a citation or value is missing, mark it explicitly as [需要核验文献/数据] instead of inventing one.`
- **Distinguish Fact from Hypothesis**: Require clear separation between established results, derived deductions, and speculative interpretations.

### 2. Discipline-Specific Controls

- **Academic Essays & Papers**:
  - Specify target genre (journal abstract, literature critique, course essay, conference paper) and academic register (formal, objective, hedged claims where appropriate, avoiding colloquial exaggeration).
  - Lock argument structure: research question -> core claim -> supporting evidence/derivation -> counterarguments/limitations -> conclusion.
  - Preserve precise domain terminology; define notation on first use.
- **Lab Reports & Experimental Analysis**:
  - Embed raw measurements, apparatus parameters, and theoretical formulas inside delimited blocks.
  - Require explicit unit checks, significant-figure rules, uncertainty/error propagation analysis, and physical interpretation of anomalies (not generic "human error" excuses).
- **Math & Formal Derivations**:
  - Require stating all assumptions, domains, and boundary conditions before manipulating equations.
  - Mandate step-by-step verification where every transformation cites the rule/theorem used (e.g., integration by parts, Jacobian determinant, Taylor remainder bound).
  - Request standard LaTeX notation for formulas while keeping surrounding prose clean and minimal.

### 3. Formatting & Polish

- Default to clean, restrained monochrome academic structure (standard numbered headings, formal tables, concise figure captions) without decorative emojis or marketing fluff.
- For Chinese domestic academic writing, specify adherence to standard Chinese academic conventions (e.g., clear abstract/keywords, objective third-person voice, no translated-English stiffness).

## Common Pitfalls

- Asking AI to "write a paper with 10 references" without supplying the references (guarantees hallucinated citations).
- Letting AI skip intermediate algebraic steps with "obviously" or "it is easy to see", hiding subtle sign or domain errors.
- Mixing persuasive blog-post rhetoric into scholarly writing.
