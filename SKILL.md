---
name: prompt-router
description: 智能提示词工程路由器，自动识别任务场景并按需加载对应领域手册，支持从零起草、现有提示词改写及基于失败结果的定向诊断迭代（GEPA思路）。内置13个互斥子模块：1.visual（海报/插画/摄影生图）2.media（AI视频/音乐/分镜）3.writing（日常/文案/汇报写作）4.academic（学术论文/实验报告/数理推理）5.slides（PPT结构/演讲逐字稿）6.coding（编程/算法/Debug/架构）7.data（数据清洗/结构化抽取/图表）8.research（深度调研/文献检索/事实核查）9.study（刷题辅导/苏格拉底自学/防认知外包）10.business（商业策划/运营/决策压测）11.translate（专业翻译/三步反思本地化）12.simulate（模拟面试/答辩/谈判演练）13.system（System Prompt/Agent/工作流）。仅在用户明确要求撰写、优化、改写、转化或诊断提示词（Prompt）时触发；普通问答、直接执行任务或日常聊天不触发。
---

# prompt-router

Intelligent prompt engineering router that classifies the user's target scenario, loads only the relevant domain playbook(s) from `references/`, and produces ready-to-use, non-bloated prompts.

## When to Use

Trigger this skill ONLY when the user explicitly asks to:

- Write, draft, generate, or design a prompt for an AI model or tool.
- Optimize, rewrite, convert, or structure a rough idea or existing prompt.
- Diagnose why a prompt produced mediocre or broken AI output and fix it.
- Design a reusable System Prompt, Agent persona, or multi-step prompt workflow.

Do NOT trigger when the user simply wants you to execute a normal task directly (e.g., "write an email", "fix this bug", "explain this theorem") without asking for a prompt.

## Routing Table (13 Orthogonal Modules)

Identify the primary module (and at most 1-2 secondary modules for genuinely compound tasks). Always read the matched file(s) from `references/` before writing the prompt.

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

## Core Workflow

### Step 1: Classify Mode and Route

1. Detect the operating mode:
   - **Draft Mode**: User gives a rough goal and wants a prompt from scratch.
   - **Refactor Mode**: User supplies an existing prompt to upgrade or adapt.
   - **GEPA Diagnosis Mode**: User shares a bad/mediocre AI output (or image) and wants to know why it failed and how to rewrite the prompt.
2. Select the matching module(s) from the Routing Table and load the corresponding file(s) from `references/`. If the user's request spans two domains (e.g., data-backed business research), load both manuals and merge their constraints without contradiction.

### Step 2: Check Information Sufficiency

Apply the **Zero-Placeholder Rule**:

- If the user already provided source text, data, or concrete constraints, embed them directly into the prompt. Never leave lazy placeholders like `[insert context here]`.
- If critical variables are missing and guessing would produce a generic prompt (e.g., target audience, exact poster copy, programming language), ask 2-3 crisp, concrete clarifying questions first OR design the prompt so the receiving AI asks the user before executing.

### Step 3: Apply Universal Anti-Bloat Discipline

Regardless of domain, enforce these four rules:

- **Adaptive Complexity**: Match prompt structure to task difficulty. Simple tasks get 1-3 crisp sentences; medium tasks get clean bulleted constraints; only complex multi-step workflows or System Prompts use structured sections or XML tags. Never inflate a simple request into a 500-word "You are a 20-year master..." template.
- **Concrete Over Vague**: Replace empty qualifiers ("high quality", "detailed", "professional", "beautiful") with verifiable criteria, explicit formats, concrete examples, or specific anti-patterns.
- **Separate Data from Instructions**: When user materials are included, isolate them with clear delimiters (triple quotes, XML tags, or Markdown fences) so the target model does not confuse content with commands.
- **GEPA Failure-First Iteration (Diagnosis Mode)**: Never patch a broken prompt blindly. First list 3-5 concrete root causes observed in the failed output, identify whether to surgically edit or scrap-and-rebuild from scratch, and then rewrite the prompt to directly eliminate those failure modes.

### Step 4: Deliver Clean Output

1. Briefly state which module(s) were routed (e.g., `已路由至：visual` or `已路由至：research + data`).
2. In GEPA Diagnosis Mode, show a concise **Root-Cause Diagnosis** before the rewritten prompt.
3. Present the final prompt inside a copy-pasteable Markdown code block.
4. Add 2-3 short bullets explaining the highest-leverage constraints added (so the user knows what to tweak if needed).

## Gotchas

- **Do not over-trigger**: If the user asks "help me design a poster" without mentioning prompts, just design the poster. Only activate `prompt-router` when the user asks to craft, convert, refine, or diagnose a prompt.
- **Never skip loading the reference file**: The value of this router comes from domain-specific heuristics inside `references/*.md`. Always fetch the matched manual before drafting.
- **Avoid prompt bloat on modern reasoning models**: Excessive chain-of-thought lecturing or theatrical persona fluff degrades accuracy. Keep every sentence earning its token cost.
- **Match target tool language**: Write prompts in the user's language by default; for image/video generation tools where English yields noticeably sharper control, provide the English prompt (preserving exact Chinese text-to-render in quotes) plus a brief Chinese note.
