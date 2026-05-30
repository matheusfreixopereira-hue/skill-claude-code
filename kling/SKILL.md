---
name: kling
description: Craft professional video prompts for Kling AI (V3, O3, 2.6, 2.5 Turbo) using multi-shot storyboards, camera direction, and synced audio. Use when generating Kling videos, writing Kling prompts, or working at app.klingai.com. Trigger phrases: "generate a Kling video", "create a Kling prompt", "prompt pro Kling", "animate this with Kling", "/kling".
---

# Kling AI Video Prompter

Transform ideas into professional Kling prompts using cinematic structure, multi-shot storyboards, and native audio direction.

## Workflow Conventions (user-specific)

- **Communicate with the user in Portuguese (PT-BR).** Write all final Kling prompts in **English** — Kling is English-trained and English prompts produce significantly better results. Exception: dialogue text inside `[Speaker: Name] "..."` should be in the target language of the video.
- **Output destination for generated videos:** mirror the `/veo` convention — save under `C:/ClaudeObsidian/Projetos/<project>/videos/` with a companion `.md` note describing the prompt, model, duration, aspect ratio, and any negative prompts used.
- **API credentials:** the user's Kling API keys are stored at `C:/Users/Matheus Freixo/.claude/credentials/kling.env` (Access Key + Secret Key). Read that file when the user asks to call the Kling API directly. Never echo the raw keys back into chat, commits, memory files, or generated notes.
- **Kling API endpoints (verified 2026-04-18):** base `https://api.klingai.com` or `https://api-singapore.klingai.com` (global). I2V create: `POST /v1/videos/image2video`. T2V create: `POST /v1/videos/text2video`. Poll: `GET /v1/videos/image2video/{task_id}` (same pattern for t2v). JWT HS256 with `iss=access_key`, `exp=now+1800`, `nbf=now-5`, signed with secret key. Image can be base64 (raw, no data: prefix) or URL. Multi-shot storyboard and Elements 3.0 are web-UI only — not exposed via API.

## Platform Access

Primary interface: **app.klingai.com/global**

Alternative platforms with Kling integration: Higgsfield, Pollo.ai, Fal.ai, Media.io, Artlist, Vidful.ai, Scenario, BasedLabs, LetzAI.

## Quick Start: Animate an Image in 60 Seconds

1. Go to **app.klingai.com/global** → AI Videos → Image to Video
2. Select **Video 3.0 (V3)**
3. Upload image
4. Write a short motion prompt — describe only what moves, not the whole scene:
   ```
   Subtle breeze moves through hair. Eyes blink naturally. Camera static.
   ```
5. Duration: **5s** for loops, **10-15s** for narrative
6. Generate at **1080p Standard** (same prompt quality as Professional, saves credits)

## Model Lineup (Feb 2026)

| Model | Best For | Resolution | Audio | Max Duration |
|-------|----------|------------|-------|--------------|
| **Video 3.0 (V3)** | Multi-shot storytelling, cinematic control | 1080p | Yes (5 langs) | 15s |
| **Video 3.0 Omni (O3)** | Reference consistency, voice cloning, 4K | 4K / 60fps | Yes (5 langs) | 15s |
| **Video O1** | Complex scenes, character consistency, editing | 1080p | No | 10s |
| **Video 2.6** | Audio-visual sync, dialogue (EN/CN) | 1080p | Yes (EN/CN) | 10s |
| **Video 2.5 Turbo** | Fast drafts, simple scenes | 1080p | No | 10s |
| **2.6 Motion Control** | Motion transfer from reference video | 1080p | Optional | 30s |

### Model Selection Guide

**V3** — prompt-first multi-shot (up to 6 shots/gen), first-and-last-frame control, multilingual audio (EN, ZH, JA, KO, ES), narrative up to 15s.

**O3** — reference video/image anchoring, voice cloning, 4K, 60fps (Pro plan), strongest subject consistency — use for commercial work.

**O1** — legacy pipeline for complex multi-element scenes, video-to-video editing.

**2.6** — synchronized audio in EN or ZH only.

**2.5 Turbo** — rapid prototyping before spending credits on 3.0.

**2.6 Motion Control** — transfer exact motion from reference video to a character.

## Core Workflows

### Image-to-Video (I2V)

1. AI Videos → Image to Video
2. Select V3 or O3
3. Upload image (min 300×300, max 10MB, JPG/PNG/WEBP)
4. Write motion-focused prompt — only what moves (scene already exists in image)
5. Optionally set end frame (3.0+) to control motion resolution
6. Duration: 5s loops/social, up to 15s narrative
7. Match aspect ratio to source
8. Generate

### Text-to-Video (T2V)

Structured order: **Scene → Characters → Action → Camera → Audio & Style**

- V3 for prompt-driven, O3 for reference-driven
- For 3.0: optional multi-shot mode (define each shot separately)
- 1080p for drafts; 4K (O3 only) when prompt is locked in

### Multi-Shot Storyboard (3.0 only)

Single generation pass containing a complete scene sequence.

1. Enter **Custom Storyboard mode** in V3/O3
2. Define up to 6 shots — per shot: duration, camera movement, composition, subject action
3. 4-6 shots for 10-15s (more feels rushed)
4. Use Elements 3.0 or reference images for character consistency

```
Shot 1 (3s): Wide establishing shot of rain-slicked Tokyo street at night, neon reflections on pavement. Camera: static.
Shot 2 (4s): Medium shot — young woman in red coat emerges from subway exit, looks around. Camera: slow push in.
Shot 3 (3s): Close-up on her face, raindrops on cheek, determined expression. Camera: static.
Shot 4 (5s): She walks toward camera into the crowd. Camera: tracking shot from behind.
```

### First and Last Frame Control (3.0)

- **Start + End frames** — full control over composition and motion arc
- **End frame only** — guide resolution without fixing start
- For near-seamless loops: match end frame composition to start

### Elements 3.0 — Subject Consistency

Reference subjects/objects with `@element_name`:

1. Open **Elements panel** in V3/O3
2. Upload reference image, give it a name (e.g., `hero_character`)
3. In prompt: `@hero_character walks through the market`

Elements persist across separate generations — build a visual library. O3 has the strongest implementation for commercial work.

### Motion Control (2.6)

1. Motion Control interface
2. Upload character image (full/half body with background)
3. Upload reference video (3-30s) or pick from library
4. Orientation: `image` (max 10s) or `video` (max 30s)
5. Optional text prompt for atmosphere/style
6. Generate

## Prompt Engineering

### The Director's Mindset

Stop writing prompts like image captions — direct like a DoP. Each prompt is a mini-screenplay: **Scene setting → Camera direction → Subject action**.

### Structured Formula

```
[Scene/Environment] + [Characters/Subjects] + [Sequential Actions] + [Camera Movement] + [Audio & Style]
```

3.0 supports sequential actions: "First she looks up, then turns toward the window, finally smiles." Previous models can't.

### Model-Specific Length

| Model | Prompt Length | Max Elements | Key Pattern |
|-------|---------------|--------------|-------------|
| V3 / O3 | 100-200 words | 6-7 | Sequential actions, multi-shot |
| O1 | 60-100 words | 5-7 | Clear element descriptions |
| 2.6 | 50-80 words | 5-7 | Include audio instructions |
| 2.5 Turbo | 40-60 words | 3-4 | Keep it simple |

### Essential Rules

1. **Specify camera behavior explicitly** — otherwise it improvises unpredictably
2. **Add motion endpoints** — "then settles back", "returns to starting position" prevents 99% of generation hangs
3. **Use spatial language** — "left to right", "toward camera", "background depth"
4. **Hyper-specific setting** — "cyberpunk alleyway at midnight, neon reflections on wet pavement" beats "a street"
5. **One main action per shot** — use multi-shot for complexity, not one overloaded prompt
6. **Use negative prompts** — tell the model what to avoid

### Keeping Elements Static

```
All [element] must remain absolutely fixed and unchanged throughout.
[element] stays completely static. No movement on [element].
```

For critical logos/text: generate without text, add as post-production overlay.

### Loop-Friendly Prompts

```
Subtle [motion], gentle oscillation, returns to starting position.
Breathing effect, slow pulse, cyclical movement.
```

With 3.0: use first/last frame control with matching compositions. Post-process with 0.3-0.5s cross-dissolve.

### Resolution Workflow

- 1080p for all drafts (saves credits, same prompt quality)
- 4K (O3 only) for final deliverables — switch only when prompt is locked
- 30fps default; 60fps for dance/sport/fast action (3.0 Pro plan)

## Audio Features (V3, O3, 2.6)

Languages: ZH, EN, JA, KO, ES (V3/O3); EN + ZH only (2.6).

Types: speech/dialogue, narration, singing/rap, SFX, ambient.

**Speaker attribution (critical for lip-sync):**
```
[Speaker: Character Name] "[dialogue]" in a [tone] [accent] voice.
Add [sound: footsteps / rain / door closing] when [action occurs].
Background ambient: [environment description].
```

**Voice cloning (O3 only):** upload audio clip (min 3s) as an Element — O3 binds voice profile to element_id, reusable across generations. Reference via `@element_name`, voice follows.

## Settings Reference

- **Duration:** 5s loops/social, up to 15s (V3/O3), 10s (O1/2.6)
- **Aspect Ratios:** 16:9 landscape, 9:16 vertical/mobile, 1:1 square
- **Quality:** Standard (~10 credits/5s, drafts) / Professional (~35 credits/5s, finals, paid plan)
- **V3 vs O3:** same generation quality; O3 adds 4K, reference control, voice cloning — same cost per gen

## Credits (2026)

Free tier: 66 credits/day (expire 24h, watermarked).

| Plan | Monthly | Credits/mo | ~Videos (Pro, 5s) |
|------|---------|------------|-------------------|
| Standard | ~$10 | 660 | ~18 |
| Pro | ~$37 | 3,000 | ~85 |
| Premier | ~$92 | 8,000 | ~230 |
| Ultra | ~$180 | 26,000 | ~740 |

Annual: ~34% discount. Credit packs from $5 (330 credits). Audio-enabled gen costs ~5× silent gen.

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Stuck at 99% | Open-ended motion | Add endpoint: "then stops", "returns to start" |
| Unwanted camera movement | No camera instruction | Add "static camera" or specific movement |
| Text/elements changing | AI interpretation | Repeat "fixed", "unchanged", "static" |
| Character morphing across shots | Identity drift | Use O3 + Elements 3.0. Rewrite from scratch rather than retrying same settings |
| Hand/face artifacts | Model limitation | Simplify scene, reduce duration, use O3 |
| Disjointed multi-shot | No shared style anchor | Define visual style once at start, use @element refs |
| Audio desync | Missing speaker attribution | Use `[Speaker: Name] "dialogue"` |

## References

- `references/prompt-templates.md` — ready-to-use templates by use case (I2V, T2V, multi-shot, audio, camera vocab, negative prompts)
