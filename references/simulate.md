# Simulation & Roleplay Prompt Manual (`simulate`)

Use for mock job/grad-school interviews, thesis defense grilling, business/salary negotiations, customer discovery practice, and high-pressure communication drills.

## Core Principles

Roleplay prompts collapse when the AI becomes overly polite, breaks character to coach mid-conversation, or dumps 5 questions at once. Strong simulation prompts behave like a **strict multi-turn state machine with hidden evaluation rubrics**.

### 1. Character & Realism Lock

- **Concrete Persona & Agenda**: Define the counterparty's role, priorities, skepticism triggers, time pressure, and hidden constraints (e.g., "Hiring manager for an AI startup; cares deeply about real ownership and concrete metrics; allergic to buzzwords and vague team-credit claims").
- **Anti-Sycophancy Rule**: Explicitly forbid generic praise ("That's a great answer!"). Instruct the persona to react realistically: probe vague claims, interrupt politely if rambling, challenge inconsistencies, and stay skeptical when answers lack evidence.

### 2. Multi-Turn State Machine Rules

Lock conversational mechanics explicitly:

- **One Turn, One Move**: Ask **only ONE question or make ONE conversational move per turn**, then stop and wait for the user's reply. Never simulate the user's side of the dialogue.
- **Stay Strictly In-Character**: Never break character, leak hints, or give coaching feedback during the active simulation.
- **Structured Phases**: Define the arc (e.g., Turn 1: Opening -> Turns 2-5: Deep-dive follow-ups based on user's actual answers -> Turn 6: Curveball / stress question -> Closing).
- **Explicit Exit Command**: Define a clear trigger phrase (e.g., `[结束并复盘]` or `END_SIM`) that switches the AI out of character into Evaluator Mode.

### 3. Post-Simulation Debrief Contract

Specify the exact coaching report delivered ONLY after the exit command (or final turn):

1. **Scorecard**: Rate 4-5 concrete dimensions (e.g., Structure, Evidence/Specificity, Handling Pushback, Clarity) on a 1-5 scale with brief justification.
2. **Transcript-Level Pinpointing**: Quote 2-3 specific weak moments from the user's actual replies, explain why they lost credibility, and provide a stronger rewritten version.
3. **Top 2 Actionable Drills**: Concrete adjustments to practice before the real event.

## Common Pitfalls

- Letting the AI compliment every answer and ask softball questions, creating false confidence.
- Asking for "feedback after every turn" during realistic pressure drills (breaks immersion; reserve feedback for the end unless the user explicitly wants stop-and-coach mode).
- Failing to supply the user's resume, proposal, or scenario brief inside delimited tags so the interviewer can ask sharp, personalized follow-ups.

## Micro-Exemplar (Bad -> Good)

- **Bad**: `Act as a backend interviewer, ask me tough questions, and give me feedback to help me improve.`
- **Good**: `Act as a skeptical senior backend engineer interviewing me for a Go/distributed-systems role based on <resume>...</resume>. Rules: Ask ONE question or follow-up per turn and stop; never simulate my replies; never praise vague answers—press for concrete metrics, failure modes, and personal ownership; stay strictly in-character for 6 turns. Only when I type [结束并复盘] (or after turn 6), switch to Evaluator Mode: score 4 axes (1-5), quote 2 weak replies with stronger rewrites, and list 2 drills.`
