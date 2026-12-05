# Media Prompt Manual (`media`)

Use for time-based generative media: AI video generation (Veo/Omni/Sora/Runway/Kling), film storyboards, and AI music or soundscape generation (Lyria/Suno/Udio).

## Part A: AI Video & Storyboard Prompts

Static image prompts describe space; video prompts must control **time, camera trajectory, and physical continuity**.

### 1. Time-Axis Structure

Organize video prompts in chronological beat order:

1. **Shot Type & Opening Frame**: Framing, subject position, setting, lighting, and lens feel (e.g., 35mm anamorphic, handheld documentary, locked tripod).
2. **Subject Motion (Concrete Physics)**: Describe one clear, physically plausible action with weight, speed, and momentum (e.g., "slowly turns head toward the window as rain streaks down the glass"). Avoid packing 4+ simultaneous complex actions into a 5-second clip.
3. **Camera Movement**: Use explicit cinematography verbs: `slow dolly-in`, `smooth pan left`, `low-angle tracking shot`, `static locked-off frame`, `subtle handheld drift`. Never combine contradictory camera moves in one shot.
4. **Temporal Progression (Start -> Middle -> End)**: State how the scene evolves from first frame to final frame (e.g., "starts in silhouette, steps into a sharp shaft of warm sunlight, settles in medium close-up").
5. **Native Audio Cues**: Specify diegetic sound, ambience, and silence (e.g., "muffled rain against glass, distant low hum of city traffic, faint wooden floor creak, no background music").

### 2. Multi-Shot Storyboard Rules

- Lock a **Visual Consistency Bible** at the top (character appearance, wardrobe, color grading, lighting setup, lens style) so every shot prompt inherits identical anchors.
- Specify shot duration (e.g., 4-6 seconds per beat), transition type (hard cut, match cut, dissolve), and exact first-frame / last-frame continuity when bridging clips.

## Part B: AI Music & Audio Prompts

### 1. Five-Layer Music Specification

1. **Genre & Era Fusion**: Be specific (e.g., "late-90s Bristol trip-hop with warm jazz Rhodes", not just "chill music").
2. **Tempo, Meter & Groove**: Give concrete BPM range and rhythmic feel (e.g., `92 BPM, swung lo-fi boom-bap groove, laid-back pocket`).
3. **Instrumentation & Sound Design**: Name 3-5 core instruments and their timbral texture (e.g., "muted upright bass, brushed snare, warm analog tape saturation, subtle vinyl crackle").
4. **Emotional Arc & Structure**: Describe dynamic movement across the track (e.g., "sparse piano intro -> enters with deep sub-bass at 0:08 -> lifts into airy synth pad swell at 0:18 -> clean decaying outro").
5. **Vocals & Lyrics Control**: State explicitly `instrumental only` OR define vocal timbre, gender/range, delivery style (intimate whisper, gritty belt, choral harmony), language, and structured lyric tags (`[Verse]`, `[Chorus]`).

### 2. Tool Syntax Adapter

- **Video Models (Veo, Omni, Sora, Kling, Runway)**: Use chronological cinematography prose (opening frame -> single physical motion -> camera verb -> end frame -> diegetic audio); keep clips to 1 coherent shot per prompt.
- **Music Models (Suno, Udio)**: Separate the **Style Prompt** (comma-separated genre, BPM, mood, instruments, vocal timbre—no narrative prose) from the **Lyrics Box** using explicit structural tags (`[Intro]`, `[Verse]`, `[Chorus]`, `[Outro]`).
- **Instrumental / Audio Models (Lyria, Soundscape)**: Use dense acoustic/timbral prose describing instrumentation, mix space, and dynamic arc; explicitly declare `instrumental only, no vocals`.

## Common Pitfalls

- Overloading a single video shot with fast cuts, morphing scenes, or unreadable small text.
- Describing music with abstract story plots ("a song about my journey through life") instead of concrete tempo, instruments, harmonic mood, and production texture.
