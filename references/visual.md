# Visual Prompt Manual (`visual`)

Use for AI image generation and editing: posters, editorial graphics, illustrations, photography, product renders, and UI concepts.

## Core Principles

Think like an **Art Director**, not a keyword spammer. Never pad prompts with empty buzzwords like "8K, masterpiece, award-winning, ultra-detailed, trending on ArtStation".

### 1. Five-Element Architecture

Build visual prompts using concrete visual directives:

1. **Medium & Aesthetic Anchor**: Specify exact medium or design lineage (e.g., Swiss International Typographic Style poster, 35mm Kodak Portra film photography, matte architectural studio render, Risograph print, minimalist editorial graphic).
2. **Single Hero Subject & Meaning**: Focus on 1 strong subject or visual metaphor that conveys the theme even if all text is hidden. Avoid cluttered collages of 5+ random props.
3. **Composition & Spatial Grid**: Define camera angle, framing, negative space, and exact placement (e.g., asymmetric left-aligned grid, corner-anchored metadata, generous matte negative space).
4. **Lighting, Materiality & Sharpness**: Describe physical light behavior (hard directional beam, chiaroscuro shadow edge, prism refraction) and tactile surfaces (brushed titanium, heavy uncoated paper grain, matte velvet) to prevent blurry, generic AI softness.
5. **Color Restraint & Aspect Ratio**: Lock palette to 2-3 deliberate colors max (e.g., matte obsidian black + incandescent dawn amber + pure white). Specify aspect ratio (`3:4`, `9:16`, `16:9`, `1:1`).

### 2. Poster & Graphic Design Specifics

- **Flat Print vs. Mockup**: Explicitly specify `flat, front-facing, full-bleed graphic design` unless a 3D mockup is requested. Forbid tables, hands, frames, borders, and drop shadows.
- **Text-Visual Integration (Anti-"Sticker Text")**: Avoid letting text float lifelessly on top of a soft stock photo. Either integrate text physically with lighting/geometry (e.g., light beam slicing across letterforms, curtain fold obscuring part of a numeral) or anchor it in a disciplined Swiss editorial grid with extreme scale contrast (giant display title vs. tiny corner metadata).
- **Exact Copy Locking**: Put every exact word to render in single quotes. Keep display copy short (2-8 Chinese characters). End with: `Render only the text listed above. Do not add any other words, dates, URLs, or placeholders.`
- **Leave Clean Text Zones**: If the user needs dense details (QR codes, schedules, long venue info), instruct a clean solid/dark negative-space zone for post-production typography instead of forcing the model to render paragraphs.

### 3. Anti-Cliché Blacklist (Negative Guidance Framed Clearly)

Prevent AI default templates (especially for Chinese event/gala posters) by explicitly ruling out:

- Decorative outer borders, corner frames, gold-beveled 3D text, gradient strokes, drop shadows.
- Stock clichés: generic fireworks, sparkles, floating musical notes, glowing stars, silhouette crowds waving glowsticks, rainbow neon gradients, plastic C4D ribbons.
- Soft-focus mush: avoid vague words like "atmospheric haze" or "dreamy glow" when crispness is required.

### 4. Tool Syntax Adapter

- **Natural-Language Models (Nano Banana, GPT-Image, Flux, Seedream)**: Write crisp art-direction prose with spatial layout, lighting physics, exact single-quoted text, and explicit negative exclusions.
- **Tag / Parameter Models (Midjourney)**: Convert to concise visual descriptor phrases separated by commas; move aspect ratio and exclusions to native flags (`--ar 3:4 --no borders, text, fireworks, neon gradients --stylize 150`) instead of prose sentences like "do not add...".

### 5. Diagnosis & Iteration Rule (GEPA)

- **Scrap vs. Edit**: If the failed image has broken composition, dated layout, or cheap template bones, **discard it and rewrite from scratch**. Never do image-to-image edits on a 20-point layout; the model stays trapped in the bad skeleton.
- **Targeted Edit**: Only preserve and edit an existing image when composition and lighting are already strong and only a localized detail (color shift, text contrast, single object swap) needs fixing. Always explicitly state what must remain unchanged.

### 6. Micro-Exemplar (Bad -> Good)

- **Bad**: `A beautiful 8K New Year gala poster, ultra-detailed, glowing fireworks, gold 3D text "跨年晚会", trending on ArtStation.`
- **Good**: `Flat, front-facing, full-bleed 3:4 Swiss minimalist poster on matte obsidian uncoated paper. One razor-sharp diagonal shaft of warm dawn amber light slices through darkness, illuminating the monumental white grotesque title '跨年之夜' in the upper-left grid; tiny metadata '2026.12.31 · 19:30' anchored bottom-right. Generous matte negative space. Render only the text listed above. No borders, no 3D gold text, no fireworks, no sparkles, no bokeh.`
