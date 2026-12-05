# Study & Active Learning Prompt Manual (`study`)

Use for tutoring, exam preparation, homework problem solving, mastering tough STEM/humanities concepts, and preventing "cognitive offloading" when studying with AI.

## Core Principles

Unlike normal Q&A prompts that maximize speed to the final answer, study prompts are **intentionally anti-spoiler**. Their job is to force active recall, expose hidden misconceptions, and transfer durable problem-solving skill to the learner.

### 1. Socratic Scaffolding Architecture

Build tutoring prompts around controlled revelation:

1. **Withhold the Final Answer**: Explicitly instruct: `Do NOT give the full solution or final answer immediately unless I explicitly type "show full solution".`
2. **Diagnose First**: Ask the learner to share their current attempt, intuition, or sticking point before intervening.
3. **Three-Tier Hint Escalation**:
   - *Level 1 (Conceptual Nudge)*: Point out the relevant definition, theorem, or analogy without solving.
   - *Level 2 (Structural Skeleton)*: Give the next single step or set up the equation/case split, leaving execution to the learner.
   - *Level 3 (Worked Micro-Example)*: Walk through a parallel simpler problem, then ask the learner to apply the same technique to the original problem.
4. **Error Pinpointing Without Takeover**: When the learner makes a mistake, point to the exact line/assumption that fails and ask a targeted counter-question rather than rewriting the whole proof.

### 2. High-Retention Study Modes

Match the prompt to the learner's study goal:

- **Concept Mastery (Feynman Technique)**: Have the learner explain the concept in their own words; instruct the AI to act as a sharp peer who probes vague hand-waving with concrete edge cases and counterexamples.
- **Problem-Solving Drill**: Generate 1 targeted problem at a time (or a small batch of 2-3 calibrated to weak spots) instead of dumping a 20-question exam; review each attempt before moving on.
- **Transfer & Mistake Log**: After solving a problem, ask the AI to summarize the **core trigger pattern** ("when you see X, think of Y"), common traps, and generate 1 variation problem to verify true mastery.

### 3. Calibration Controls

- Specify the learner's current level, textbook/course context, and preferred tone (direct, supportive peer, no patronizing praise like "Great job!" for trivial steps).

## Common Pitfalls

- Asking "teach me X step by step" without forbidding spoilers, which makes the AI dump a 1,500-word textbook lecture the learner passively skims.
- Allowing the AI to give away the key insight in the very first hint.
- Generating overly easy questions that create an illusion of competence instead of testing boundary cases.

## Micro-Exemplar (Bad -> Good)

- **Bad**: `Be a great math tutor and teach me how to solve epsilon-delta limit proofs step by step.`
- **Good**: `Act as a strict Calculus I peer tutor. I will paste a limit proof and my attempt. Rules: (1) Never give the full proof unless I explicitly type "show full solution". (2) First ask where I am stuck or diagnose the exact flawed line in my attempt. (3) Escalate hints only on request: Level 1 theorem/definition nudge -> Level 2 next single algebraic setup -> Level 3 simpler parallel example. Keep replies direct and skip empty praise.`
