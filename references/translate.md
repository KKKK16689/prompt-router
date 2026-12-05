# Translation & Localization Prompt Manual (`translate`)

Use for academic paper translation, technical documentation, literary/editorial localization, business correspondence, and eliminating stiff "translationese" (翻译腔).

## Core Principles

Single-pass "translate this to Chinese/English" prompts produce literal, awkward prose and inconsistent terminology. Borrow the proven **3-Stage Reflective Translation Workflow** (inspired by Andrew Ng's `translation-agent`) whenever quality matters.

### 1. Context & Glossary Lock

Before translating, anchor four variables:

- **Source & Target Context**: Text type (academic paper, UI strings, keynote speech, legal notice), target reader expertise, and target region/dialect (e.g., Simplified Chinese mainland academic convention, US idiomatic English).
- **Register & Fidelity Dial**: Specify where on the spectrum the output should sit:
  - *High Fidelity* (legal, technical specs, formal exams): zero omission, exact logical scope.
  - *Natural Fluency* (essays, marketing, UI, speeches): restructure syntax completely for native idiomatic flow.
- **Locked Glossary (术语表)**: Provide key terms and fixed mappings (`term -> translation`) plus explicit rules on which terms/acronyms to keep untranslated (e.g., API names, proper nouns, first-mention parenthetical originals).
- **Format Preservation**: Lock Markdown, LaTeX equations, HTML tags, code blocks, or placeholder variables so they remain completely untouched.

### 2. Three-Stage Reflective Workflow (For High-Stakes Texts)

Adapt execution style to the target model:

- **Standard Chat LLMs**: Instruct the model to execute internally (or show cleanly when requested):
  1. **Stage 1 - Faithful Literal Draft**: Translate accurately without dropping nuances, logical qualifiers, or hedging words.
  2. **Stage 2 - Critical Self-Review**: Audit the draft against the source along 4 axes:
     - *Accuracy*: mistranslations, reversed logic, dropped modifiers, over-interpretation.
     - *Terminology*: consistency with the glossary and domain norms.
     - *Fluency / Anti-Translationese*: flag stiff passive voice, overly long modifier chains ("的...的...的"), and unnatural source-language sentence order.
     - *Register*: match the target publication's authentic voice.
  3. **Stage 3 - Polished Final Translation**: Rewrite from scratch incorporating all Stage 2 fixes. Output only Stage 3 by default (unless the user wants to inspect Stage 2 notes).
- **Native Reasoning Models (Gemini Thinking / o3 / R1)**: Keep the 4 audit criteria (Accuracy, Terminology, Anti-Translationese, Register) and glossary lock, but omit verbose multi-stage output scaffolding—let native reasoning handle the draft-and-critique pass and output only the polished translation.

### 3. Long-Document Consistency

For long articles or multi-chapter documents, instruct the model to maintain a running glossary table across chunks and preserve cross-section pronoun/terminology consistency.

## Common Pitfalls

- Translating word-for-word in one pass without specifying target audience or register.
- Letting the model "helpfully" rewrite or summarize technical claims instead of preserving exact logical strength (e.g., turning "suggests" into "proves").
- Breaking LaTeX formulas, code identifiers, or Markdown links during translation.
