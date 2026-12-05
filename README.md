# prompt-router

> 一个基于 **Router（智能路由）+ 按需加载（Progressive Disclosure）** 架构的通用提示词工程 Agent Skill。内置 13 套正交领域手册，自动识别任务场景并生成精准、克制、可直接使用的 Prompt。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skill](https://img.shields.io/badge/Format-SKILL.md-black.svg)](SKILL.md)

## 为什么需要 `prompt-router`？

市面上许多提示词优化器容易陷入两个极端：
1. **八股文膨胀症**：把一句简单需求硬扩写成 500 字的“你是一位拥有 20 年经验的资深大师……”废话模板，反而稀释指令、加重 AI 腔。
2. **一招鲜通吃**：写代码需要 I/O 契约与边界条件，做海报需要网格版式与物理光影交互，刷题自学需要刻意隐藏答案——不同领域的底层提示词逻辑截然不同，套用同一套模板必然全线平庸。

`prompt-router` 采用 **单入口路由 + 13 份独立领域手册** 的架构：
- **平时零污染**：对外只暴露 1 个极简技能入口（frontmatter 元数据高度压缩），彻底杜绝多技能互抢触发与常驻 Token 浪费；仅在路由命中特定场景时才按需读取对应手册。
- **目标模型与工具适配**：自动区分普通对话 LLM、原生推理模型（Gemini Thinking / o3 / R1）、自然语言生图/视频工具（Nano Banana / Flux / Veo / Sora）与标签参数型工具（Midjourney / Suno），输出贴合目标语法的 Prompt。
- **支持复合挂载**：面对跨领域需求（例如“带数据可视化的深度商业调研”），可同时加载 2–3 份手册融合约束。
- **三模式运行**：自动识别 **从零起草（Draft）**、**现有提示词改写（Refactor）** 以及 **基于失败输出的定向诊断重构（GEPA Diagnosis，内置独立诊断手册 `references/gepa.md`）**。
- **反废话底层纪律**：严格遵守按复杂度分档（简单任务绝不过度扩写）、零懒人占位符（明确区分运行时变量 `{{var}}` 与防幻觉标记）、数据与指令隔离。

---

## 内置 13 个正交子模块

| 分类 | 模块名 | 手册文件 | 覆盖场景 | 核心提示词机制 |
| :--- | :--- | :--- | :--- | :--- |
| **创作与表达** | `visual` | `references/visual.md` | 海报、插画、摄影、产品图、UI 概念图 | 瑞士网格版式、图文物理光影交互、锐利材质与反土味黑名单 |
| | `media` | `references/media.md` | AI 视频生成、分镜脚本、AI 音乐/音效 | 时间轴运镜轨迹、物理动作连贯、首尾帧衔接、BPM 与声场层次 |
| | `writing` | `references/writing.md` | 日常提问、文章、邮件、汇报与社媒文案 | 自适应详略、零占位符、去 AI 腔、锚定受众语气 |
| | `academic` | `references/academic.md` | 学术论文、实验报告、数理证明与推导 | 严禁编造文献与数据、论证链条闭环、公式与误差分析规范 |
| | `slides` | `references/slides.md` | PPT 大纲、单页版式与演讲逐字稿 | SCQA / 金字塔结构、一页一论点、严格分离页面精简字与讲者稿 |
| **技术与数据** | `coding` | `references/coding.md` | 代码生成、算法实现、Debug、重构与架构 | 环境版本与 I/O 契约、边界异常用例前置、防臆造 API |
| | `data` | `references/data.md` | 数据清洗、结构化抽取、统计分析与图表 | 强 Schema 锁定（JSON/CSV）、缺失值规范、强制代码计算禁心算 |
| **认知与决策** | `research` | `references/research.md` | 深度行业/技术调研、文献综述、事实核查 | 检索维度拆解、信源权重分层、正反观点对冲、区分事实与推论 |
| | `study` | `references/study.md` | 刷题辅导、概念深挖、防“认知外包”自学 | 反向防剧透——刻意隐藏答案，采用三级渐进提示与苏格拉底追问 |
| | `business` | `references/business.md` | 商业策划、活动运营、竞品分析、决策压测 | 前置预算与资源硬约束、多视角压力测试、事前验尸（Pre-Mortem） |
| **专项与元工程** | `translate` | `references/translate.md` | 学术文献翻译、技术文档与长文本地化 | 三步反思流水线（直译 → 术语/语病审计 → 意译）+ 术语表锁定 |
| | `simulate` | `references/simulate.md` | 模拟面试、答辩质询、商业谈判与高压演练 | 多轮状态机防出戏、单回合单动作、隐藏评分项与结束后复盘 |
| | `system` | `references/system.md` | System Prompt、Agent 角色与多步工作流 | 模块化指令架构、规则冲突审计、基于失败轨迹的定向重构 |

---

## 目录结构

```text
prompt-router/
├── SKILL.md                  # 主路由指令、目标工具适配与全局纪律（Agent Skill 入口）
├── README.md                 # 项目说明文档
├── LICENSE                   # MIT 开源协议
├── .gitignore
├── evals/
│   └── cases.md              # 16 条回归评测用例（触发边界 / 复合路由 / 工具适配 / GEPA）
└── references/               # 13 份领域手册 + 1 份通用 GEPA 诊断手册（按需加载）
    ├── academic.md
    ├── business.md
    ├── coding.md
    ├── data.md
    ├── gepa.md               # 跨领域失败轨迹诊断与迭代手册
    ├── media.md
    ├── research.md
    ├── simulate.md
    ├── slides.md
    ├── study.md
    ├── system.md
    ├── translate.md
    ├── visual.md
    └── writing.md
```

---

## 安装与使用

本项目采用通用的 `SKILL.md` + `references/` 规范，可直接用于支持 Agent Skills 的 AI 工具（如 Antigravity、Claude Code、Cursor、Gemini Skills 等）。

### 1. 克隆或下载仓库

```bash
git clone https://github.com/KKKK16689/prompt-router.git
```

### 2. 挂载到你的 Agent 工具

将整个 `prompt-router/` 文件夹复制或软链接到对应客户端的技能目录（例如工作区 `.agents/skills/prompt-router` 或 Antigravity 全局技能目录 `~/.gemini/config/skills/prompt-router`），客户端即可自动读取 `SKILL.md` 中的元数据并在需要时触发。

推荐使用软链接 / 目录联接，方便拉取或修改仓库后自动同步：

```powershell
# Windows (PowerShell，无需管理员权限)
New-Item -ItemType Junction -Path "$HOME\.gemini\config\skills\prompt-router" -Target "<你的本地路径>\prompt-router"
```

```bash
# macOS / Linux
ln -s "<你的本地路径>/prompt-router" "$HOME/.gemini/config/skills/prompt-router"
```

### 3. 日常使用示例

无需记忆特殊命令，直接用自然语言说明提示词需求即可自动路由：

- **生图提示词（触发 `visual`）**
  > “帮我写一个生图提示词：做一张先锋极简风格的 3:4 竖版跨年晚会海报，要求光影与文字产生真实物理互动，拒绝照片贴字感。”
- **复合调研与数据（触发 `research + data`）**
  > “帮我写一个 Deep Research 提示词，调研 2026 年主流大模型推理成本趋势，并输出严格对齐口径的对比表。”
- **防认知外包自学（触发 `study`）**
  > “帮我写一个用于高数和数学分析刷题的提示词，要求 AI 不要直接给答案，而是先看我的思路再一步步启发。”
- **GEPA 失败诊断重构（触发对应模块 + 诊断模式）**
  > “这是我之前写的一段代码生成提示词和翻车结果，帮我诊断哪里出了问题并重写。”

---

## 设计灵感与致谢

本技能的底层设计吸收并融合了多个优秀开源提示词工程实践的核心思想：
- 零占位符与自适应复杂度设计（参考 `github/awesome-copilot`、`linshenkx/prompt-optimizer`）
- 场景模式化拆解与事实核查结构（参考 `danielmiessler/Fabric`）
- 模块化系统指令架构（参考 `langgptai/LangGPT`）
- 数据与指令隔离及 Few-shot 锚定原则（参考 `anthropics/prompt-eng-interactive-tutorial`）
- 三步反思翻译流水线（参考 `andrewyng/translation-agent`）
- 基于失败轨迹根因诊断的定向优化思路（参考 DSPy / GEPA）

## License

本项目基于 [MIT License](LICENSE) 开源。
