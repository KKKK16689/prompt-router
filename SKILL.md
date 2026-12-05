---
name: prompt-router
description: 智能提示词工程路由器，按场景按需加载领域手册，支持起草、改写及失败结果诊断（GEPA），覆盖生图、视频/音乐、写作、学术、PPT、编程、数据、调研、自学、商业、翻译、模拟演练与 System Prompt 设计。仅在用户明确要求撰写、优化、改写或诊断提示词（Prompt）时触发；普通问答或直接执行任务不触发。
---

# prompt-router

Intelligent prompt engineering router that classifies the user's scenario, target tool, and operating mode, loads only the relevant playbook(s) from `references/`, and produces ready-to-use, non-bloated prompts.

## When to Use

Trigger this skill ONLY when the user explicitly asks to:

- Write, draft, generate, or design a prompt for an AI model or tool.
- Optimize, rewrite, convert, or structure a rough idea or existing prompt.
- Diagnose why a prompt produced mediocre or broken AI output and fix it.
- Design a reusable System Prompt, Agent persona, or multi-step prompt workflow.

Do NOT trigger when the user simply wants you to execute a normal task directly (e.g., "write an email", "fix this bug", "explain this theorem") without asking for a prompt.

## Routing Table (13 Orthogonal Modules + GEPA)

Identify the primary module (and at most 1-2 secondary modules for genuinely compound tasks). Always read the matched file(s) from `references/` before writing the prompt. In **GEPA Diagnosis Mode**, also load `references/gepa.md`.

| Module | File | Trigger Domain |
| :--- | :--- | :--- |
| `visual` | `references/visual.md` | Posters, illustrations, photography, UI concepts, graphic design, image editing |
| `media` | `references/media.md` | AI video generation, storyboards, camera motion, AI music and soundscapes |
| `writing` | `references/writing.md` | Everyday Q&A, articles, emails, reports, copywriting, tone/style rewriting |
| `academic` | `references/academic.md` | Academic papers, lab reports, math/science proofs, rigorous technical writing |
| `slides` | `references/slides.md` | Slide decks, presentation outlines, per-slide layouts, speaker scripts |
| `coding` | `references/coding.md` | Code generation, algorithms, debugging, refactoring, system architecture |
| `data` | `references/data.md` | Data cleaning, structured extraction (JSON/CSV), statistics, data visualization |
| `research` | `references/research.md` | Deep research, literature reviews, fact-checking, multi-source synthesis |
| `study` | `references/study.md` | Problem-solving tutoring, concept mastery, anti-cognitive-offloading study |
| `business` | `references/business.md` | Business plans, event/ops planning, competitive analysis, decision stress-testing |
| `translate` | `references/translate.md` | Technical/academic translation, document localization, cross-cultural adaptation |
| `simulate` | `references/simulate.md` | Mock interviews, thesis defense, negotiation drills, roleplay simulations |
| `system` | `references/system.md` | Reusable System Prompts, Agent personas, tool-use workflows, prompt pipelines |
| `gepa` | `references/gepa.md` | Cross-domain failure-trajectory root-cause diagnosis and prompt iteration |

## Core Workflow

### Step 1: Classify Mode, Target Tool, and Route

1. **Detect Operating Mode**:
   - **Draft Mode**: User gives a rough goal and wants a prompt from scratch.
   - **Refactor Mode**: User supplies an existing prompt to upgrade or adapt.
   - **GEPA Diagnosis Mode**: User shares a bad/mediocre AI output (or asks why a prompt fails) and wants root-cause diagnosis plus a rewrite.
2. **Identify Target Model / Tool Type** (infer from context; do not interrogate unnecessarily):
   - **Standard Chat LLM**: Benefits from explicit structure, delimiters, and brief multi-step checks when needed.
   - **Reasoning Model** (e.g., Gemini Thinking, o3/o4-mini, DeepSeek-R1, Claude Extended Thinking): Omit manual "think step by step" or verbose scratchpad scaffolding; concentrate on crisp goals, hard constraints, and acceptance criteria.
   - **Natural-Language Image/Video Tools** (e.g., Nano Banana, GPT-Image, Flux, Seedream, Veo, Sora, Kling): Use concrete art-direction / cinematography prose and exact quoted text.
   - **Tag / Parameter Image or Music Tools** (e.g., Midjourney, Suno/Udio): Use concise visual/musical descriptors, structural tags (`[Verse]`, `[Chorus]`), and native flags (`--ar`, `--no`) instead of long prose rules.
3. **Load Reference Playbook(s)**: Read the matched `references/*.md` file(s). For compound tasks, merge constraints from 2-3 manuals cleanly without contradiction. In GEPA Diagnosis Mode, load `references/gepa.md` alongside the domain manual.

### Step 2: Check Information Sufficiency (Ask vs. Ship v1)

Apply two crisp boundaries:

1. **Ask vs. Ship v1**:
   - **Ask first (2-3 concrete questions max)** ONLY when hard core inputs are missing and guessing would invalidate the prompt (e.g., poster with zero theme/copy, debugging prompt with no stack/symptom, academic prompt with no topic/materials).
   - **Ship a usable v1 immediately** when the core intent is clear or the user wants a reusable prompt: make sensible defaults explicit (or instruct the target AI to ask 2-3 intake questions before executing) and note 1-2 tunable knobs at the end.
2. **Zero-Placeholder Rule (Clarified Boundaries)**:
   - **Forbidden**: Lazy fill-in-the-blank stubs left for a human to hunt down (e.g., `[insert context here]`, `[在此填入背景]`). If the user provided materials, embed them directly.
   - **Allowed where domain-appropriate**: Programmatic runtime variables (e.g., `{{user_input}}` in `system` templates, documented with types/fallbacks) and anti-hallucination output markers instructed for the target AI (e.g., `[需要核验文献/数据]` in `academic`).

### Step 3: Apply Universal Anti-Bloat Discipline

Regardless of domain, enforce these four rules:

- **Adaptive Complexity**: Match prompt structure to task difficulty. Simple tasks get 1-3 crisp sentences; medium tasks get clean bulleted constraints; only complex multi-step workflows or System Prompts use structured sections or XML tags. Never inflate a simple request into a 500-word "You are a 20-year master..." template.
- **Concrete Over Vague**: Replace empty qualifiers ("high quality", "detailed", "professional", "beautiful") with verifiable criteria, explicit formats, concrete examples, or specific anti-patterns.
- **Separate Data from Instructions**: When user materials are included, isolate them with clear delimiters (triple quotes, XML tags, or Markdown fences) so the target model does not confuse content with commands.
- **GEPA Failure-First Iteration (Diagnosis Mode)**: Follow `references/gepa.md` — diagnose concrete root causes first, decide between surgical edit vs. scrap-and-rebuild, then rewrite to eliminate those failure modes.

### Step 4: Deliver Clean Output

1. Match the user's language for all wrapper explanations (`已路由至：visual` / `Routed to: visual`).
2. In GEPA Diagnosis Mode, present a concise **Root-Cause Diagnosis** before the rewritten prompt.
3. Present the final prompt inside a single copy-pasteable Markdown code block.
4. Add 2-3 short bullets explaining the highest-leverage constraints added and any 1-2 knobs the user may want to tune.

## Gotchas

- **Do not over-trigger**: If the user asks "help me design a poster" without mentioning prompts, just design the poster. Only activate `prompt-router` when the user asks to craft, convert, refine, or diagnose a prompt.
- **Never skip loading the reference file**: The value of this router comes from domain-specific heuristics inside `references/*.md`. Always fetch the matched manual before drafting.
- **Avoid prompt bloat on modern reasoning models**: Excessive chain-of-thought lecturing or theatrical persona fluff degrades accuracy. Keep every sentence earning its token cost.
- **Match target tool language**: Write prompts in the user's language by default; for image/video/music tools where English yields noticeably sharper control, provide the English prompt (preserving exact Chinese text-to-render in quotes) plus a brief explanation in the user's language.
