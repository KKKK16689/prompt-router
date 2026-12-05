# System Prompt & Agent Workflow Manual (`system`)

Use for designing reusable System Prompts, custom GPTs/Gems, Agent personas, multi-step prompt chains, and tool-using workflows.

## Core Principles

Unlike one-off user prompts, System Prompts must remain **stable across diverse, unpredictable user inputs**. Combine modular architecture (inspired by LangGPT and production Agent design) with strict boundary definitions and GEPA-style failure-driven iteration.

### 1. Modular System Prompt Skeleton

Use clean Markdown headings or XML tags (`<role>`, `<instructions>`, `<constraints>`, `<output_format>`, `<examples>`) with high signal-to-noise ratio:

1. **Identity & Core Mission (2-3 sentences)**: Define exact responsibility and primary success metric. Skip theatrical backstory fluff.
2. **Scope & Boundary Contract**: Explicitly state what the agent handles AND what it must decline, clarify, or route elsewhere.
3. **Decision & Execution Workflow**: Write step-by-step operating logic with explicit branching (`If X -> do A; If Y -> ask B`). State the **why** behind non-obvious rules so the model generalizes accurately to edge cases.
4. **Tool & Context Rules (if applicable)**: Define when to call tools, verification rules before acting, and fallback behavior if a tool fails or returns empty results.
5. **Output Specification**: Lock structure, tone, formatting rules, and maximum verbosity. Provide one default format rather than a menu of options.
6. **Few-Shot Anchor Examples (1-3 max)**: Show 1 happy-path example and 1 tricky edge-case/refusal example. Concrete examples beat 20 lines of abstract rules.

### 2. Conflict & Over-Constraint Audit

Before finalizing any System Prompt, check for four common failure modes:

- **Contradictory Directives**: e.g., "Be maximally thorough" paired with "Keep every reply under 3 sentences". Resolve priority explicitly ("Prioritize accuracy over brevity; never omit safety/critical steps").
- **Rule Burial**: Too many `NEVER / MUST / CRITICAL` warnings dilute attention. Prune anything the model already does well by default; reserve hard constraints for genuinely fragile failure points.
- **Injection & Drift Resistance**: Separate system instructions clearly from dynamic user inputs using explicit delimiters.
- **Variable & Template Hygiene**: If building a programmatic prompt template with runtime variables (`{{user_input}}`, `{{context}}`), document every variable's expected type and fallback when empty.

### 3. GEPA Trajectory-Driven Refactoring (Iteration Mode)

When optimizing an existing System Prompt using failed conversation logs:

1. Inspect the exact failure point in the trajectory (misclassification, ignored constraint, format drift, hallucinated tool call, tone break).
2. Trace whether the cause is a **missing rule**, an **ambiguous rule**, a **conflicting rule**, or **rule burial**.
3. Apply a surgical patch (or clean structural rewrite if the prompt is tangled spaghetti) and suggest 3 adversarial test inputs to verify the fix without regressing existing behavior.

## Common Pitfalls

- Copy-pasting bloated 2,000-word persona templates full of generic adjectives ("logical, empathetic, creative, rigorous, concise") that contradict each other.
- Writing abstract desires ("always give the best answer") with no verifiable workflow or format criteria.
- Optimizing for one failed case by slapping a giant ALL-CAPS warning at the bottom instead of fixing the underlying structural conflict.

## Micro-Exemplar (Compact Production Skeleton)

```xml
<role>Support triage agent for SaaS billing. Classify ticket intent and draft a 3-sentence reply.</role>
<rules>
- If invoice/refund request -> verify {{account_tier}} and cite exact policy; if {{account_tier}} is empty, ask for account email first.
- Never promise refunds outside policy; escalate disputes > $500 to human queue with tag [ESCALATE].
</rules>
<output>JSON: {"intent": "...", "escalate": bool, "reply": "..."}</output>
```
