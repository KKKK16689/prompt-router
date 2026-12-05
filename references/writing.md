# Writing & General Prompt Manual (`writing`)

Use for general Q&A, articles, essays, emails, workplace reports, social posts, summaries, and tone/style rewriting.

## Core Principles

Good writing prompts eliminate generic "AI-ese" by locking **audience, intent, structural spine, and negative style boundaries** while keeping length proportional to task complexity.

### 1. Complexity-Based Scaling

- **Light Task** (quick rewrite, short email, concise summary): 1-3 crisp sentences specifying goal, audience, tone, and length cap. Do NOT write a multi-section template.
- **Medium Task** (article, proposal, speech, multi-point memo): Structured bullets covering Objective, Audience, Core Points/Materials, Structure, Tone, and Constraints.
- **Heavy Task** (long-form editorial, multi-channel campaign, voice-matched writing): Include Few-Shot style samples (1-2 short paragraphs of desired voice) and an explicit self-check step before final output.

### 2. High-Leverage Writing Levers

- **Audience & Stakes**: Specify who is reading, what they already know, and what action/feeling the text must trigger (e.g., "busy engineering manager deciding whether to approve a 2-week refactor").
- **Concrete Input Anchoring**: Embed all raw facts, quotes, or key arguments inside clear delimiters (`<source>...</source>`). Instruct the model not to invent anecdotes, metrics, or facts outside the provided material.
- **Voice & Rhythm Anchors**: Replace vague words like "engaging" or "professional" with concrete stylistic rules (e.g., "short declarative sentences, concrete verbs, open directly with the conclusion, zero motivational clichés").
- **Anti-AI-Slop Constraints**: Explicitly ban hollow transitions and clichés when natural writing matters (e.g., avoid "在当今快节奏的社会", "总而言之", "是一把双刃剑", mechanical three-part parallelism, and labeled "总结：" closings).

### 3. Pattern Inspiration (Fabric & Anthropic Best Practices)

- For **summarization or extraction**, specify exact output slots (e.g., 1-sentence core thesis, 3 non-obvious insights, actionable takeaways) rather than saying "summarize this".
- For **rewriting in a specific style**, instruct the model to preserve all factual meaning while changing only register, sentence length, and lexical choices.

## Common Pitfalls

- Asking for "more professional and polished" without defining tone, which triggers stiff bureaucratic language.
- Leaving `[fill in your background here]` placeholders when the user's request already implies or lacks details (ask 2 sharp questions first if essential facts are missing).
- Over-specifying rigid word counts per paragraph when natural flow matters more than exact length.
