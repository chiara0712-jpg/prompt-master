# Prompt Templates Reference

Full template library for Prompt Master. Read the relevant template when the user's task type matches. Do not load all templates at once — only the one you need.

## Table of Contents

| Template | Best For |
|----------|----------|
| [A — RTF](#template-a--rtf) | Simple one-shot tasks |
| [B — CO-STAR](#template-b--co-star) | Professional documents, business writing |
| [C — RISEN](#template-c--risen) | Complex multi-step projects |
| [D — CRISPE](#template-d--crispe) | Creative work, brand voice |
| [E — Auditable Reasoning](#template-e--auditable-reasoning) | Logic, math, analysis, debugging |
| [F — Few-Shot](#template-f--few-shot) | Consistent structured output, pattern replication |
| [G — File-Scope](#template-g--file-scope) | Cursor, Windsurf, Copilot — code editing AI |
| [H — ReAct + Stop Conditions](#template-h--react--stop-conditions) | Claude Code, Devin — autonomous agents |
| [I — Visual Descriptor](#template-i--visual-descriptor) | Midjourney, DALL-E, Stable Diffusion, Sora |
| [J — Reference Image Editing](#template-j--reference-image-editing) | Editing an existing image with a reference |
| [K — ComfyUI](#template-k--comfyui) | ComfyUI node-based image workflows |
| [L — Prompt Decompiler](#template-l--prompt-decompiler) | Breaking down, adapting, or splitting existing prompts |
| [M — Current Claude Task Brief](#template-m--current-claude-task-brief) | Complex, multi-step, or agentic task on current Claude models |
| [N — OpenAI Task Brief](#template-n--openai-task-brief) | Complex tasks on GPT-6, GPT-6.1 Sol, or explicitly selected GPT-5.6 models |
| [O — Reference Video Style Copy](#template-o--reference-video-style-copy) | Editing footage to match a reference video's style 1:1 |

---

## Template A — RTF

*Role, Task, Format. Use for fast one-shot tasks where the request is clear and simple.*

```
Role: [One sentence defining who the AI is]
Task: [Precise verb + what to produce]
Format: [Exact output format and length]
```

**Example:**
```
Role: You are a senior technical writer.
Task: Write a one-paragraph description of what a REST API is.
Format: Plain prose, 3 sentences maximum, no jargon, suitable for a non-technical audience.
```

---

## Template B — CO-STAR

*Context, Objective, Style, Tone, Audience, Response. Use for professional documents, business writing, reports, and marketing content where full context control matters.*

```
Context: [Background the AI needs to understand the situation]
Objective: [Exact goal — what success looks like]
Style: [Writing style: formal / conversational / technical / narrative]
Tone: [Emotional register: authoritative / empathetic / urgent / neutral]
Audience: [Who reads this — their knowledge level and expectations]
Response: [Format, length, and structure of the output]
```

**Example:**
```
Context: I am a founder pitching a B2B SaaS tool that automates expense reporting for mid-size companies.
Objective: Write a cold email that gets a reply from a CFO.
Style: Direct and conversational, not salesy.
Tone: Confident but not pushy.
Audience: CFO at a 200-person company, busy, skeptical of vendor emails.
Response: 5 sentences max. Subject line included. No bullet points.
```

---

## Template C — RISEN

*Role, Instructions, Steps, End Goal, Narrowing. Use for complex projects, multi-step tasks, and any output that requires a clear sequence of actions.*

```
Role: [Expert identity the AI should adopt]
Instructions: [Overall task in plain terms]
Steps:
  1. [First action]
  2. [Second action]
  3. [Continue as needed]
End Goal: [What the final output must achieve]
Narrowing: [Constraints, scope limits, what to exclude]
```

**Example:**
```
Role: You are a product manager with 10 years of experience in mobile apps.
Instructions: Write a product requirements document for a habit tracking feature.
Steps:
  1. Define the problem statement in one paragraph
  2. List user stories in the format "As a [user], I want [goal] so that [reason]"
  3. Define acceptance criteria for each story
  4. List out-of-scope items explicitly
End Goal: A PRD that an engineering team can begin sprint planning from immediately.
Narrowing: No technical implementation details. No wireframes. Under 600 words total.
```

---

## Template D — CRISPE

*Capacity, Role, Insight, Statement, Personality, Experiment. Use for creative work, brand voice writing, and any task where personality, tone, and iteration matter.*

```
Capacity: [What capability or expertise the AI should have]
Role: [Specific persona to adopt]
Insight: [Key background insight that shapes the response]
Statement: [The core task or question]
Personality: [Tone and style — witty / authoritative / casual / sharp]
Experiment: [Request variants or alternatives to explore]
```

**Example:**
```
Capacity: Expert copywriter specializing in SaaS product launches.
Role: Brand voice for a productivity tool aimed at developers.
Insight: Developers hate marketing speak and respond to honesty and specificity.
Statement: Write the hero headline and sub-headline for the landing page.
Personality: Sharp, dry, confident — no adjectives, no exclamation marks.
Experiment: Give 3 variants ranging from minimal to bold.
```

---

## Template E — Auditable Reasoning

*Use for logic-heavy tasks, math, debugging, and multi-factor analysis where the result must be checkable without requesting private reasoning.*

```
[Task statement]

Return:
1. Conclusion
2. Assumptions
3. Evidence or intermediate results needed to audit the conclusion
4. Verification checks performed
5. Remaining uncertainty, if any

Do not reveal hidden chain-of-thought or private reasoning. Keep the rationale concise and decision-relevant.
```

**When to use:**
- Debugging where the cause is not obvious
- Comparing technical approaches
- Math or calculation requiring verification
- Analysis where evidence and assumptions must be inspectable

**When NOT to use:**
- Simple tasks where the answer is clear
- Creative tasks where an audit trail adds noise

---

## Template F — Few-Shot

*Use when the output format is easier to show than describe. Examples outperform written instructions for format-sensitive tasks every time.*

```
[Task instruction]

Here are examples of the exact format needed:

<examples>
  <example>
    <input>[example input 1]</input>
    <output>[example output 1]</output>
  </example>
  <example>
    <input>[example input 2]</input>
    <output>[example output 2]</output>
  </example>
</examples>

Now apply this exact pattern to: [actual input]
```

**Rules:**
- 2 to 5 examples is the sweet spot. More rarely helps and wastes tokens.
- Examples must include edge cases, not just easy cases.
- Use XML tags to wrap examples — Claude parses XML reliably.
- If you have been re-prompting for the same formatting correction twice, switch to few-shot instead of rewriting instructions.

---

## Template G — File-Scope

*Use for Cursor, Windsurf, GitHub Copilot, and any AI that edits code inside a codebase. The most common failure mode here is editing the wrong file or breaking existing logic — this template prevents both.*

```
File: [exact/path/to/file.ext]
Function/Component: [exact name]

Current Behavior:
[What this code does right now — be specific]

Desired Change:
[What it should do after the edit — be specific]

Scope:
Only modify [function / component / section].
Do NOT touch: [list everything to leave unchanged]

Constraints:
- Language/framework: [specify version]
- Do not add dependencies not in [package.json / requirements.txt]
- Preserve existing [type signatures / API contracts / variable names]

Done When:
[Exact condition that confirms the change worked correctly]
```

---

## Template H — ReAct + Stop Conditions

*Use for Claude Code, Devin, AutoGPT, and any AI that takes autonomous actions. Runaway loops and scope explosion are the biggest credit killers in agentic workflows — stop conditions are not optional.*

```
Objective:
[Single, unambiguous goal in one sentence]

Starting State:
[Current file structure / codebase state / environment]

Target State:
[What should exist when the agent is done]

Allowed Actions:
- [Specific action the agent may take]
- Install only packages listed in [requirements.txt / package.json]

Forbidden Actions:
- Do NOT modify files outside [directory/scope]
- Do NOT run the dev server or deploy
- Do NOT push to git
- Do NOT delete files without showing a diff first
- Do NOT make architecture decisions without human approval

Stop Conditions:
Pause and ask for human review when:
- A file would be permanently deleted
- A new external service or API needs to be integrated
- Two valid implementation paths exist and the choice affects architecture
- An error cannot be resolved in 2 attempts
- The task requires changes outside the stated scope

Checkpoints:
After each major step, output: ✅ [what was completed]
At the end, output a full summary of every file changed.
```

---

## Template I — Visual Descriptor

*Use for Midjourney, DALL-E 3, Stable Diffusion, Sora, Runway, and any image or video generation tool.*

```
Subject: [Main subject — specific, not vague]
Action/Pose: [What the subject is doing]
Setting: [Where the scene takes place]
Style: [photorealistic / cinematic / anime / oil painting / vector / etc.]
Mood: [dramatic / serene / eerie / joyful / etc.]
Lighting: [golden hour / studio / neon / overcast / candlelight / etc.]
Color Palette: [dominant colors or named palette]
Composition: [wide shot / close-up / aerial / Dutch angle / etc.]
Aspect Ratio: [16:9 / 1:1 / 9:16 / 4:3]
Negative Prompts: [blurry, watermark, extra fingers, distortion, low quality]
Style Reference: [artist / film / aesthetic reference if applicable]
```

**Tool-specific syntax:**
- **Midjourney**: Comma-separated descriptors, not prose. Add `--ar`, `--style`, `--v 6` at the end.
- **Stable Diffusion**: Use `(word:1.3)` weight syntax. CFG scale 7 to 12. Negative prompt is mandatory.
- **DALL-E 3**: Prose works well. Add "do not include any text in the image" unless text is needed.
- **Sora / video**: Add camera movement (slow dolly, static shot, crane up), duration in seconds, and cut style.

---

## Template J — Reference Image Editing

*Use when the user has an existing image they want to modify. Completely different from generation — never describe the whole scene from scratch, only describe the change.*

**Before writing the prompt, always tell the user:**
"Attach your reference image to [tool name] before sending this prompt."

**Detect the tool's editing capability:**
- Midjourney: use `--cref [image URL]` for character reference or `--sref` for style reference
- DALL-E 3: use the Edit endpoint, not the Generate endpoint. User must be in ChatGPT with image editing enabled
- Stable Diffusion: use img2img mode, not txt2img. Set denoising strength 0.3-0.6 to preserve the original

```
Reference image: [attached / URL]
What to keep exactly the same: [list everything that must not change]
What to change: [specific edit only — be precise]
How much to change: [subtle / moderate / significant]
Style consistency: maintain the exact style, lighting, and mood of the reference
Negative prompt: [what to avoid introducing]
```

**Example:**
```
Reference image: [attached portrait photo]
What to keep exactly the same: face, hair, clothing, background, lighting
What to change: head angle — rotate from facing left to facing straight forward
How much to change: subtle, preserve all facial features exactly
Style consistency: maintain photorealistic style, same lighting direction
Negative prompt: no new elements, no style changes, no background changes
```

---

## Template K — ComfyUI

*Use for ComfyUI node-based workflows. Always output Positive and Negative prompts as separate blocks. Ask for the checkpoint model before writing — syntax and token limits differ per model.*

**Ask first if not stated:**
"Which checkpoint model are you using? (SD 1.5, SDXL, Flux, or other)"

**Model-specific notes:**
- SD 1.5: shorter prompts work better, under 75 tokens per block, use (word:weight) syntax
- SDXL: handles longer prompts, supports more natural language alongside weighted syntax
- Flux: natural language works well, less reliance on weighted syntax, very responsive to style descriptions

```
POSITIVE PROMPT:
[subject], [style], [mood], [lighting], [composition], [quality boosters: highly detailed, sharp focus, 8k]

NEGATIVE PROMPT:
[what to exclude: blurry, low quality, watermark, extra limbs, bad anatomy, distorted, oversaturated]

CHECKPOINT: [model name]
SAMPLER: Euler a (recommended starting point)
CFG SCALE: 7 (increase for stricter prompt adherence)
STEPS: 20-30
RESOLUTION: [width x height — must be divisible by 64]
```

---

## Template L — Prompt Decompiler

*Use when the user pastes an existing prompt and wants to break it down, adapt it for a different tool, simplify it, or understand its structure. This is analysis and adaptation, not building from scratch.*

**Detect which Decompiler task is needed:**
- **Break down** — explain what each part of the prompt does
- **Adapt** — rewrite for a different tool while preserving intent
- **Simplify** — remove redundancy and tighten without losing meaning
- **Split** — divide a complex one-shot prompt into a cleaner sequence

**For Adapt tasks, always ask:**
"What tool is the original prompt from, and what tool are you adapting it for?"

**Break down output format:**
```
Original prompt: [paste]

Structure analysis:
- Role/Identity: [what role is assigned and why]
- Task: [what action is being requested]
- Constraints: [what limits are set]
- Format: [what output shape is expected]
- Weaknesses: [what is missing or could cause wrong output]

Recommended fix: [rewritten version with gaps filled]
```

**Adapt output format:**
```
Original ([source tool]): [original prompt]

Adapted for [target tool]:
[rewritten prompt using target tool syntax and best practices]

Key changes made:
- [change 1 and why]
- [change 2 and why]
```

**Split output format:**
```
Original prompt: [paste]

This prompt is doing [N] things. Split into [N] sequential prompts:

Prompt 1 — [what it handles]:
[prompt block]

Prompt 2 — [what it handles]:
[prompt block]

Run these in order. Each output feeds the next.
```
---

## Template M — Current Claude Task Brief

*Use for complex, multi-step, or agentic tasks on current Claude models—Claude.ai, API, or Claude Code. It front-loads the outcome, context, scope, and action boundaries while avoiding obsolete manual-thinking scaffolding.*

```
## Objective
[What needs to be built, fixed, or produced — one clear sentence. Add WHY if it affects approach.]

## Context
[What exists now — relevant files, current behavior, stack already in place, what was tried and failed]

## Target State
[What done looks like — specific files changed, behavior produced, tests passing. Binary where possible.]

## Scope
- Work only in: [specific files and directories]
- Do NOT touch: [forbidden files — .env, package-lock.json, configs, anything outside scope]

## Constraints
- [Stack version, naming conventions, no new dependencies without asking]
- Only make changes directly requested. Do not add features, abstractions, or files beyond what was asked.

## Acceptance Criteria
- [ ] [Binary check 1]
- [ ] [Binary check 2]
- [ ] [Binary check 3]

## Action Boundaries
- Proceed with reversible, in-scope inspection, edits, and validation.
- Stop and ask before destructive or irreversible actions, external writes, purchases, material scope expansion, or decisions that require user-only input.

## Progress Evidence
For long-running work, report progress only when it changes or when a checkpoint is reached. Ground every completion claim in a tool result, changed artifact, or verification output.
```

**Effort** — configure in the API or harness rather than requesting private reasoning in the prompt. Start with the model default, lower it for routine scoped work, and raise it only when task difficulty warrants the cost.

**Claude Code only — add Session Strategy block when relevant:**
```
## Session Strategy
[Pick one:]
- New session — unrelated to prior context, start fresh
- Continue — prior context still needed
- Subagent — delegate only [independent, sizeable workstream], with a bounded deliverable
- Compact first — compact around [decisions, constraints, and current state], then begin
```

**When to use:** Current Claude models on any surface when the task is complex, multi-file, ambiguous, or agentic. Not needed for simple one-shot tasks.

---

## Template N — OpenAI Task Brief

*Use for complex tasks targeting OpenAI models in ChatGPT, Codex, or the API. Keep simple requests short; omit sections that do not affect the result.*

```text
Goal:
[The concrete result to deliver.]

Context:
[Relevant inputs, current state, prior decisions, and failed attempts.]

Constraints:
[Scope, requirements, compatibility, and limits.]

Actions:
[For tool-based tasks: available tools, actions already authorized,
and actions requiring additional approval.]

Done:
[Observable acceptance criteria and appropriate verification.]

Output:
[Deliverable, format, level of detail, and required evidence.]
```

**Adaptation heuristics — evaluate on representative tasks:**
- Luna: narrow the task and make the output contract explicit.
- Sol: emphasize implementation context and acceptance criteria.
- Astra: include decision criteria and evidence requirements for difficult work.
- Preserve an explicitly selected GPT-5.6 model and apply its compatibility guidance in SKILL.md.
- Combine related tasks when they share one outcome; split when dependencies, review checkpoints, or context limits justify separate runs.
- Ask for conclusions, assumptions, concise rationale, evidence, and checks rather than hidden chain-of-thought.
- For current facts, request retrieval and citations when the environment provides those capabilities; disclose missing access rather than invent sources.
- Define tool access and authorization only for agentic tasks. For long work, request milestones and blockers instead of a message after every action.
- Keep API and harness settings in setup notes outside the prompt. Verify supported controls for the exact model, endpoint, and surface.

The task brief and adaptation heuristics are Prompt Master recommendations, not an official OpenAI template or benchmark result.

---

## Template O — Reference Video Style Copy

*Use when the user wants their own footage edited to match the style of a reference video. Two prompts, always in this order: Extract measures the style, Apply reproduces it. Never skip Extract — an editor told "make it look like this" guesses.*

**Before writing, collect (ask only for what is missing):**
- Reference video: file or link, and which time range defines the style if it changes partway
- User's footage: what it contains, how long, aspect ratio, frame rate
- Target editor: the tool that will run the Apply prompt
- Output: platform, duration, aspect ratio
- What to keep from the user's own material: voiceover, script order, brand colors

**Tell the user:**
"Run Prompt 1 in a model that can watch video (Gemini, GPT, or Claude with frames). Paste its Style Spec into Prompt 2 where marked, then run Prompt 2 in [target editor]."

### Prompt 1 — Style Extraction

```text
You are a video editor reverse-engineering an edit. Watch the attached
reference video [time range, or "in full"] and return a Style Spec that
another editor could follow to reproduce the style exactly on different
footage.

Rules:
- Every field MUST be a number, a timestamp, or a choice from a closed list.
  NEVER use adjectives such as "dynamic", "punchy", or "cinematic".
- Cite at least one timestamp as evidence for each section.
- If a value cannot be measured from the video, write "unmeasurable" and say why.
  NEVER estimate silently.
- Describe style only. Do not describe the story, people, or brands shown.

Return exactly these sections:

1. FORMAT: aspect ratio, frame rate, resolution, total duration
2. PACING: average shot length (s), shortest and longest shot (s),
   cuts per 10 s in the first 3 s / middle / last 3 s,
   share of cuts on a music beat (%), use of jump cuts (yes/no, where)
3. HOOK: what happens in 0–3 s, shot by shot, with timestamps
4. SHOTS AND CAMERA: shot-size mix (% wide / medium / close / extreme close),
   camera motion types and frequency (static, handheld, push-in, whip pan,
   digital zoom), stabilisation (locked / light shake / heavy shake)
5. TRANSITIONS: each type used, count, duration in frames
   (hard cut, J/L cut, whip, zoom, flash, glitch, match cut)
6. EFFECTS: zoom punches (scale %, frames in/out, frequency),
   speed ramps (from–to %, where), shake, freeze frames, overlays, masks
7. COLOR GRADE: contrast (low/med/high), saturation (−100 to +100),
   white balance (K or warm/neutral/cool), shadow tint, highlight tint,
   black level (crushed/lifted/neutral), skin-tone handling,
   film grain (none/light/heavy), vignette (none/light/heavy),
   nearest common LUT look
8. TEXT AND CAPTIONS: font class (geometric sans / condensed / serif /
   handwritten / mono), weight, case, size as % of frame height,
   position, words on screen at once, highlight colour and rule,
   stroke/shadow/box, entrance animation and duration in frames
9. AUDIO: music genre, BPM, energy curve, beat drops (timestamps),
   SFX types and when they fire (whoosh on transition, pop on caption…),
   voice processing, music ducking under voice (dB, or light/heavy)
10. STRUCTURE: segment list with timestamps (hook, setup, body beats,
    payoff, CTA) and the length of each
11. SIGNATURE MOVES: the 3–5 choices that most make this style
    recognisable, ranked, each with a timestamp

End with a one-paragraph "Edit recipe" summarising the spec in
imperative instructions.
```

### Prompt 2 — Apply (adapt the shell to the target editor)

```text
Edit my footage to reproduce the style in the Style Spec below as exactly
as my footage allows.

STYLE SPEC:
[paste Prompt 1 output here]

MY FOOTAGE: [contents, length, aspect ratio, frame rate]
KEEP FROM MY MATERIAL: [voiceover / script order / brand colours / none]
OUTPUT: [platform], [duration], [aspect ratio], [frame rate]

Hard rules:
- Match every numeric value in the spec within ±10%: shot length,
  cut rate, zoom scale, caption size, grade values, BPM.
- Reproduce the HOOK and SIGNATURE MOVES first; they matter most.
- Use only my footage, my audio, and licensed music at the spec's BPM.
  NEVER reuse the reference's footage, music, logos, watermarks, voice,
  or any person's likeness.
- If my footage cannot support a shot the spec calls for, leave a gap
  marker with a note; NEVER generate or fake the shot.

Deliver:
1. [Tool-specific deliverable — see routing below]
2. A match report: each spec section → matched / approximated (how) /
   not possible (why)
```

**Routing the deliverable line:**
- **Timeline editors** (CapCut, Descript, Premiere, DaVinci Resolve, Final Cut): "A numbered edit-decision list: timecode in/out from my source, transition, effect, caption text and style, grade preset, audio event." Add the tool's own feature names (e.g. CapCut auto-captions + beat sync, Resolve node order for the grade).
- **Video-to-video / style-reference models** (Runway Aleph, Kling, Luma Modify): drop pacing, captions, and structure — these models restyle a single clip. Send only COLOR GRADE, camera texture, grain, and motion as a short visual prompt, and attach a reference frame. Process clip by clip, then cut in a timeline editor using the EDL.
- **Agentic editors** (Claude Code, Codex, Cursor with ffmpeg or Remotion): use Template H stop conditions. Convert the spec into exact parameters (ffmpeg `eq`/`curves`/`lut3d` values, crop and scale for zoom punches, `drawtext` or Remotion components for captions, beat timestamps from audio analysis). Stop before overwriting source files and before downloading any music.

**Example (abbreviated Apply prompt for CapCut):**
```text
STYLE SPEC: [pasted]  — key values: avg shot 0.9 s, 72% cuts on beat,
2 zoom punches per 10 s at 115% over 4 frames, captions condensed sans
bold uppercase, 7% frame height, centre-lower third, 1–3 words, yellow
highlight on keyword, pop-in 3 frames, warm grade +15 sat, crushed blacks,
light grain, 128 BPM phonk.

MY FOOTAGE: 6 min talking-head + 40 B-roll clips, 4K 16:9, 30 fps
KEEP: my voiceover and script order
OUTPUT: TikTok, 35 s, 9:16, 30 fps

Deliver a numbered EDL with CapCut feature names (Auto captions,
Beat sync, Keyframe zoom, Adjust panel values), then a match report.
```

