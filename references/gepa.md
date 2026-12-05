# GEPA Failure-Driven Diagnosis Manual (`gepa`)

Load alongside the matched domain manual whenever the user asks to diagnose why a prompt produced weak, off-track, or broken AI output and iterate on it.

## 1. Input Triage (Graceful Handling)

- **Prompt + Failed Output (Full GEPA)**: Run root-cause diagnosis directly against the observed failure trace, then rewrite.
- **Prompt Only (No Failed Output)**: Run a **Static Conflict & Ambiguity Audit** using the 6-class taxonomy below, deliver an upgraded v1, and invite the user to paste 1 concrete failed output for a targeted round-2 GEPA pass.
- **Failed Output Only (No Original Prompt)**: Infer the likely missing constraints from the failure symptoms, deliver a clean replacement prompt from scratch, and note that sharing the original prompt enables surgical diffs.

## 2. Six-Class Root-Cause Taxonomy

Diagnose 3-5 concrete causes anchored to observable evidence (never vague feedback like "the prompt wasn't clear enough"):

1. **Under-Constrained Cliché Drift (欠约束默认套路)**: Missing anchor for medium, audience, edge cases, or negative boundaries, causing the model to fall back on generic templates (AI-ese, stock fireworks, textbook dumps).
2. **Contradictory Directives (指令冲突)**: Two rules pull in opposite directions (e.g., "exhaustive analysis" + "under 100 words"; "creative freeform" + "strict schema") with no priority hierarchy.
3. **Rule Burial / Signal Dilution (规则埋没)**: Key constraints are buried inside 500 words of persona fluff or 15 competing `MUST/NEVER` warnings so the model drops the critical one.
4. **Over-Constrained Rigidity (过度约束僵化)**: Micromanaging internal reasoning steps or conflicting micro-rules causes unnatural, brittle, or degraded output—especially on modern reasoning models.
5. **Data–Instruction Mixing (数据与指令混淆)**: Source text, code, or logs are pasted inline without delimiters, causing the model to ignore instructions, copy source errors, or treat user data as commands.
6. **Target Model / Tool Mismatch (目标模型/工具错配)**: Prompt syntax does not fit the target runtime (e.g., long prose negative rules sent to Midjourney; manual CoT lecturing sent to a reasoning model; mental arithmetic requested without Python execution).

## 3. Scrap vs. Surgical Edit Decision Rule

State this judgment explicitly before rewriting:

- **Surgical Edit**: Keep the existing prompt skeleton when the overall structure and output direction work well and only 1-2 localized defects failed (missing edge case, weak delimiter, minor tone/color drift).
- **Scrap & Rebuild**: Discard the original prompt and rewrite from scratch when the prompt is tangled spaghetti, suffers from structural contradictions, or produced a fundamentally broken layout/output skeleton (patching a 20-point base keeps the model trapped in the bad skeleton).

## 4. Verification & Anti-Regression

After delivering the rewritten prompt, suggest **1-3 quick test checks** (including at least 1 edge or adversarial case) so the user can confirm the failure mode is eliminated without breaking previously working behavior.
