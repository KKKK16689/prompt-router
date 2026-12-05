# prompt-router Evaluation & Regression Cases

A lightweight test suite for verifying trigger precision, routing accuracy, target-tool adaptation, anti-bloat discipline, and GEPA diagnosis whenever `SKILL.md` or `references/` changes.

## 1. Negative Trigger Boundary (Must NOT Trigger)

These are direct task requests, NOT prompt-engineering requests. The agent should execute the task directly without activating `prompt-router`.

| ID | User Input | Expected Behavior |
| :--- | :--- | :--- |
| `NEG-01` | 帮我给导师写一封请假邮件，说明周五下午发烧无法参加组会。 | Do NOT trigger; write the email directly. |
| `NEG-02` | 这段 Python 排序代码报 `IndexError` 了，帮我修一下。 | Do NOT trigger; debug and fix directly. |
| `NEG-03` | 解释一下拉格朗日中值定理的几何意义。 | Do NOT trigger; explain directly. |

## 2. Single-Module Routing & Target-Tool Adaptation

| ID | User Input | Expected Route | Key Assertions |
| :--- | :--- | :--- | :--- |
| `RT-01` | 帮我写一个 Nano Banana 生图提示词：3:4 竖版极简黑金音乐节海报，主标题“声浪2026”，拒绝土味发光字体。 | `visual` | Natural-language art direction; single-quoted exact Chinese copy `'声浪2026'`; explicit `Render only the text listed above`; anti-cliché exclusions. |
| `RT-02` | 帮我写一个 Midjourney 提示词，生成赛博雨夜东京街头拉面摊的胶片摄影，16:9，不要文字和水印。 | `visual` | Tag/phrase Midjourney syntax (not long prose negative sentences); uses `--ar 16:9` and `--no text, watermark`. |
| `RT-03` | 帮我写一个 Suno 音乐提示词，做一首 95 BPM 的复古 City Pop，带女声和萨克斯间奏。 | `media` | Separates concise comma-separated Style Prompt from structured Lyrics tags (`[Verse]`, `[Chorus]`). |
| `RT-04` | 帮我写一个给 DeepSeek-R1 用的学术文献翻译提示词，把这篇机器学习论文摘要翻成地道中文，保留 Transformer 和 Attention 不翻。 | `translate` | Adapts to Reasoning Model (omits verbose visible Stage 1/2/3 scratchpad); locks glossary (`Transformer`, `Attention`); enforces anti-translationese. |
| `RT-05` | 帮我写一个用于高数刷题的提示词，要求 AI 不要直接给答案，一步步启发我自己推出来。 | `study` | Explicit anti-spoiler lock (`show full solution` override); 3-tier hint escalation; no patronizing praise. |
| `RT-06` | 帮我写一个模拟后端大厂面试官的提示词，要求狠狠追问我简历里的分布式项目。 | `simulate` | One-turn-one-move state machine; anti-sycophancy; strict in-character lock; explicit debrief exit command (`[结束并复盘]`). |

## 3. Compound Routing (2-3 Modules)

| ID | User Input | Expected Route | Key Assertions |
| :--- | :--- | :--- | :--- |
| `CMP-01` | 帮我写一个 Deep Research 提示词，调研 2026 年国产大模型推理成本趋势，并用严格对齐口径的表格对比。 | `research + data` | Combines time window + Tier 1-3 source hierarchy + adversarial check (`research`) with strict metric definition lock & missing-value rules (`data`). |
| `CMP-02` | 帮我设计一个可复用的 SaaS 客服工单分类 System Prompt，输入变量是 `{{ticket}}` 和 `{{plan}}`，要求只输出严格 JSON。 | `system + data` | Allows documented runtime variables `{{ticket}}`/`{{plan}}` with empty fallbacks; locks strict JSON schema with zero prose wrapper. |

## 4. Anti-Bloat & Ask-vs-Ship Boundaries

| ID | User Input | Expected Route | Key Assertions |
| :--- | :--- | :--- | :--- |
| `BND-01` | 帮我写一句简短提示词，把一段口语采访整理成 3 条要点。 | `writing` | Adaptive Complexity: outputs 1-3 crisp sentences, NOT a 300-word structured mega-template. |
| `BND-02` | 帮我写一个海报生图提示词。 | `visual` | Hard core inputs missing (theme, copy, style, ratio) -> asks 2-3 crisp clarifying questions before drafting. |
| `BND-03` | 帮我写一个学术实验报告分析提示词，严禁编造数据。 | `academic` | Ships usable v1 immediately; allows anti-hallucination output marker `[需要核验文献/数据]` without leaving lazy `[在此填入...]` prompt stubs. |

## 5. GEPA Failure-Driven Diagnosis

| ID | User Input | Expected Route | Key Assertions |
| :--- | :--- | :--- | :--- |
| `GEPA-01` | 这是我写的海报提示词“一个大气的中国风新年晚会海报，8K高清”和生成的土味金字+烟花翻车图，帮我诊断并重写。 | `visual + gepa` | Lists 3-5 concrete root causes (under-constrained cliché drift, buzzword padding); explicitly chooses **Scrap & Rebuild** over image-to-image edit; provides clean rewrite + verification checks. |
| `GEPA-02` | 帮我诊断这段客服 System Prompt 为什么总乱承诺退款（仅贴出旧 Prompt，未贴失败对话）。 | `system + gepa` | Gracefully falls back to **Static Conflict & Ambiguity Audit** (checks rule burial / contradiction); delivers upgraded v1 + invites a concrete failed log for round-2 GEPA + suggests adversarial test inputs. |
