# Presentation & Slides Prompt Manual (`slides`)

Use for creating PowerPoint/Keynote/Slides outlines, per-slide copy, visual layout specs, and speaker scripts for pitches, course presentations, defenses, and briefings.

## Core Principles

The biggest failure in AI-generated slides is producing **"document-on-a-slide" walls of text**. A strong slides prompt enforces **strict separation between visual slide content and spoken delivery**.

### 1. Narrative Architecture First

Specify the overarching story arc before generating individual slides:

- **Persuasive / Pitch / Proposal**: SCQA (Situation -> Complication -> Question -> Answer) or Problem -> Insight -> Solution -> Evidence -> Call to Action.
- **Analytical / Briefing / Defense**: Pyramid Principle (Conclusion first -> 3 MECE supporting pillars -> Data/Method proof -> Limitations & Next Steps).
- **Specify Constraints**: Total slide count, presentation time budget (e.g., 5 minutes = ~6-8 content slides), and audience expertise level.

### 2. Per-Slide Output Contract

Instruct the target AI to output each slide with 4 distinct, clearly labeled layers:

1. **Action Title (结论式标题)**: A single crisp sentence stating the takeaway of that slide (not a lazy topic label like "Market Analysis", but "Tier-2 cities grew 3x faster than Tier-1 in 2026").
2. **On-Slide Content (页面精简字)**: Strictly capped (e.g., max 3-4 bullets, <= 12 words/20 Chinese chars per bullet, OR a compact 3x3 table / key metric callout). Zero prose paragraphs.
3. **Visual & Layout Directive (视觉与版式建议)**: Concrete visual encoding (e.g., "Left: 2-column comparison card; Right: trend line chart highlighting Q3 inflection; avoid stock clip-art").
4. **Speaker Notes (讲者逐字稿)**: Natural spoken language that expands on the slide's context, transitions smoothly to the next slide, and never just reads the bullet points verbatim.

### 3. Visual Restraint & Pacing

- Enforce **One Core Idea Per Slide**: If a slide tries to prove two things, instruct the model to split it.
- Specify pacing cues in speaker notes (e.g., `[停顿2秒]`, `[强调数据]`, estimated speaking time per slide) to match the total time limit.

## Common Pitfalls

- Asking "write a PPT about X" without separating on-slide text from speaker notes, producing 200-word paragraphs per slide.
- Using generic topic headers ("Introduction", "Analysis", "Conclusion") that force the audience to guess the point.
- Forgetting time limits, resulting in 25 slides for a 5-minute presentation.
