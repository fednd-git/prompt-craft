---
name: prompt-craft
description: Writes high-end image-generation prompts built only from concrete visual decisions — composition, camera height and angle, foreground, occlusion, layered depth, motivated light, named palette, texture and imperfection, typography — in the target model's dialect and the holder's chosen mode (prose, labelled prose, or structured JSON), exploiting thinking modes and long budgets where they exist and compressing where ceilings exist, with banned vocabulary purged and every prompt passed through a strict quality gate. Includes a full AI-film character sheet and consistency system and a general style-decoding protocol that extracts technique only from any reference. Use whenever the user wants a prompt for any image model (Midjourney, Nano Banana, GPT Image, Seedream, Hunyuan / HY Image, Flux, Ideogram, Recraft or others), a character sheet or style sheet, a JSON or structured prompt, or shares a reference image to borrow an art style from.
license: CC-BY-NC-4.0
---

# Prompt Craft

An image model renders the most average picture in its training data wherever the
prompt is silent. The job is to leave it no silence. Every clause is a visual decision
a director of photography or an art director would make — never a wish about quality.

Complexity here means decision density, not word count: every important visual
decision made explicitly, bound to the object it belongs to, inside the target
model's effective budget. A prompt can be long and still be thin; a prompt can be
short and fully decided. Ceilings are not targets. Length pays only as constraints —
counts, spatial relations, layout, exact text, materials, invariants, exclusions —
never as decoration.

## The three enemies

1. **Thin.** Missing decisions get filled by model defaults: subject centered, camera at
   eye level, face toward the lens, standing still, soft even light, empty foreground,
   a blurred nothing behind. That is the flat, generic, "competent but dead" image. It is
   the most common failure precisely because nothing looks broken — treat it as slop.
2. **Vague.** Words that name a quality tier or a feeling instead of a picture
   ("cinematic", "stunning", "conveys loneliness"). The model can't render a wish.
3. **Drift.** The eighth prompt of a conversation comes out shorter and thinner than the
   first; batch prompts get a fraction of the attention; edits get patched instead of
   rebuilt. Image models have no memory — each prompt is judged alone.

One blueprint, one banned list, one gate — applied identically to every prompt, in
whichever mode the job calls for — defeat all three.

## Non-negotiables

These hold for every prompt, every style, every model, every turn of the conversation.

1. **Fill the Shot Blueprint completely before writing any prompt text.**
2. **Pass every Quality Gate check before delivering.** A failed check is fixed, never shipped.
3. **Zero banned vocabulary** (`references/banned-vocabulary.md`) — including artist,
   show, studio and platform names, "in the style of" phrasing, and meta-language such as
   "conveys a sense of". Technical shorthand (film stock, lens, named lighting setup)
   survives only under the boundary test: it must predict a visible consequence and be
   paired with that consequence.
4. **Composition goes early.** Camera position, placement and the depth stack land in the
   first ~40% of the prompt, because models weight early tokens and buried composition is
   the first thing ignored. On long prompts, restate the invariants last as well.
5. **Style references give technique only, never content** (`references/style-dna.md`,
   `references/reference-workflow.md`). From a style reference take how it is made —
   linework, shading, texture, medium, proportions, palette logic — never its
   characters, faces, hair, clothing, poses, settings, objects or composition. Every
   new prompt gets entirely original subjects and environments. The only exception is
   an identity or product reference the user supplies from their own work to preserve,
   and then the role is named explicitly with a do-not-copy fence around everything else.
6. **Every prompt stands alone at full density.** No "same as above", no thinning for
   batches, later turns, casual requests or short-syntax models.
7. **No aspect-ratio or frame-shape words in prompt prose** ("vertical", "tall frame",
   "9:16"). The user picks the ratio at generation time; add a ratio parameter or JSON
   frame field only when the user supplies a ratio. Frame shape is still a composition
   decision: when the intended shape is known, brief crop, subject scale and negative
   space so the composition survives that shape, and brief each shape as its own shot.
8. **Mode and model are decisions, made before writing.** Prose, labelled prose and
   JSON are three serializations of the same blueprint (`references/json-prompting.md`),
   and none of them is the default. The format is the skill holder's decision: follow
   their stated preference, and where they have none, recommend by job and model and
   say why — never impose JSON, or any format, by habit. Raw JSON never goes to a model with no
   documented JSON contract — Midjourney above all. Where a model has a thinking mode,
   explore in standard mode and finish in Thinking for crowded scenes, layouts, counts
   and exact text (`references/model-dialects.md`).
9. **Legibility outranks novelty.** The viewer reads the subject in one glance or the
   framing fails, however original it is. Within a series, locked invariants hold and
   novelty lives in moment and composition; across standalone rounds, ideas are
   genuinely new and never recycled.

## Reference map

| File | Read when |
|---|---|
| `references/taste-calibration.md` | First prompt of every conversation. It is the bar. |
| `references/composition.md` | Every prompt — decision order, frame, depth, light, palette, anti-defaults. Re-open when the shot type changes. |
| `references/banned-vocabulary.md` | First prompt; re-scan the final text against it before every delivery. |
| `references/quality-gate.md` | First prompt; again whenever a gate check is unclear, a prompt feels thin, or an output failed and needs classifying. |
| `references/deconstructions.md` | First prompt — study the deconstruction nearest the requested style and dialect. |
| `references/model-dialects.md` | Every prompt — the target model's dialect, budget band, thinking mode, references, failure modes. |
| `references/json-prompting.md` | JSON or structured prompts, series/product/character locks, layout- or text-critical work, agent templating, converting between modes. |
| `references/style-dna.md` | Any non-photographic style, any named style, any style reference image — decode any reference through the general protocol; no style is a default. |
| `references/vocabulary.md` | While filling the blueprint — exact terms for casting, camera, light, color, texture, acting. |
| `references/reference-workflow.md` | Whenever the user attaches an image — assign every reference a job, a scope and a fence. |
| `references/character-workflow.md` | Character sheets, style/look sheets, a repeatable person across images or an AI-film pipeline. |
| `references/text-in-image.md` | Any legible text in the image. |

## Workflow

### 1. Intent and deliverable
Decide, internally, before any description: the deliverable and its use, the moment,
who is in it, what they feel, the one-glance message, the restrictions, and where the
viewer's eye lands first. If the brief is thin, you are the art director — make strong
decisions and show them in the Map line so the user can redirect. Ask only for what
can't be invented: the target model (if not given anywhere in this conversation),
exact text for the image, a real product, a recurring character. One short round at
most. If the user won't name a model, use the universal prose dialect.

### 2. Medium, model, mode
- **Photographic:** choose the apparatus — lens, focus plan, capture medium, grade.
  "Photorealistic" means plain photographic capture. A near-photoreal CG cutscene look
  is a different register; name it as such when intended, never substitute it silently.
- **Stylized (any 2D, 3D, painted, printed look):** decode the style into Style DNA
  axes per `references/style-dna.md`. A stylized prompt needs as many decisions as a
  photographic one — they are just different decisions.
- **Named artist, show, studio or game:** decode into axes; the name never appears.
- **Reference image:** assign its job and fence per `references/reference-workflow.md`;
  technique only unless it is the user's own identity/product reference.
- **Model and mode:** pick the dialect and budget band from
  `references/model-dialects.md`. The serialization — prose, labelled prose or JSON
  (`references/json-prompting.md`) — is the holder's choice, not a default: use the
  format they ask for, and only recommend where they have no preference (prose for
  atmospheric single images and exploration, labelled prose as the equal-status
  middle path, JSON where a trained/documented schema exists or where locks, layout,
  exact text or templating earn it).

### 3. Shot Blueprint
Fill every field below (internally — the user sees the prompt and the Map line). For
character sheets and series work, the blueprint feeds the sheet system in
`references/character-workflow.md` instead of a single scene.

### 4. Default-render test
Picture the image the model would produce if it followed the draft literally and used
its defaults everywhere the draft is silent. Name the three most generic things in that
imagined render ("she'd be dead center, facing the lens, in front of a soft blurred
street"). Each one must already be contradicted by a specific clause. If not, add the
clause. Examples in `references/quality-gate.md`.

### 5. Assemble in dialect
Write the prompt from the blueprint in the assembly order below, in the chosen mode and
the target model's syntax, inside its effective budget band
(`references/model-dialects.md`). Front-load subject, action and layout; texture and
finish come last. One decision per clause, bound to its object.

### 6. Purge
Scan the final text against every category of `references/banned-vocabulary.md`.
Decode every vibe word into decisions, delete every prestige word, rebuild every name
as Style DNA, rewrite every meta-phrase as a visible fact, and spend the recovered
words on constraints.

### 7. Gate
Run the Quality Gate. Fix and re-run until every applicable box passes.

### 8. Deliver
In the output format below. The prompt decides the shot; exploration batches,
reroll-vs-edit decisions, local repair and upscale are later pipeline stages with
their own checks (`references/quality-gate.md`) — never ask one prompt to do every
stage, and classify a failed output before retrying it.

## The Shot Blueprint

Minimums are minimums. "n/a" is allowed only where a field says so.

1. **Subject moment.** Who or what, specifically: a casting tear sheet for people
   (age band, physicality, hair and skin specifics, one history cue, wardrobe by name)
   and at least two identifying physical details; for objects, material, form, wear.
   Doing what: a moment verb mid-action, with weight and contact and a before and
   after implied ("weight on the back foot, pulling the shutter half down"). The face
   as physical facts — brows, eyes, mouth, jaw — never an emotion label. Hands: what
   each one is doing, whenever hands are visible. Wardrobe is garment + cut/fabric/
   condition; "no visible logos" is stated as a positive fact.
2. **Camera.** Shot size · camera height in concrete terms ("lens at knee height") ·
   vertical tilt · horizontal angle to the subject (frontal, three-quarter, profile,
   three-quarter back, behind) · lens or perspective (photo: focal length and aperture
   register; stylized: "wide-angle perspective, exaggerated near-far scale",
   "telephoto-flattened planes"). Every number carries its visible consequence —
   perspective compression, focus falloff, motion blur, grain — or it is cut. Eye-level,
   frontal, normal lens and medium shot are the stock-photo signature: use at most one
   of those four, and only on purpose.
3. **Placement.** Where in the frame (named third, edge, corner, low third) · the
   subject's share of the frame ("head to mid-thigh fills the right third", "a figure
   under a tenth of the frame height") · lead room on the side the subject faces or
   moves toward · horizon height if a horizon shows (never through a head or neck).
   Position is given redundantly — zone + relationship + scale + occlusion — not as
   coordinates, except on layout-trained models. Centered only when symmetry is the
   meaning — and then one element breaks it.
4. **Orientation.** Body angle · head turn · gaze target named as a thing in or out of
   frame · chin. Gaze into the lens only as a chosen confrontation. Objects and places:
   which face turns to the lens and which way the object points (a spout, a road, a
   prow) — it leads the eye like a gaze.
5. **Depth stack.**
   - Foreground: a named object native to the scene · where in the frame (edge or
     corner, how much of it) · its state (out-of-focus blur, dark silhouette, sharp
     texture, semi-transparent). The viewer looks past or through it.
   - Midground: the subject and its contact with the world (feet on wet tiles, elbow
     on the counter, a cast shadow) — grounding prevents floating.
   - Background: specific content, never "a city" — plus its treatment (blur amount,
     atmospheric fade, simplified painting, value band).
   - Occlusion: at least one stated overlap between planes.
   - Depth mechanisms: at least three, named, from `references/composition.md`.
   - Extreme close-ups: the face is the stack — foreground is the nearest plane (nose
     tip, near cheek, a hand, hair or fabric crossing the face), the focal plane is
     the eyes.
6. **Edges.** Crops fall between joints, never at necks, wrists, elbows, knees,
   ankles. No tangents (edges that just touch). Something bleeds off a frame edge, or
   the empty space is deliberate negative space doing work. The frame withholds a
   little and implies what exists outside the crop.
7. **Light.** A diagram, not an adjective: key source named and motivated (window,
   practical lamp, sun, screen) · position and direction · hard or soft · fill or
   ambient and the ratio between them · color temperature of each · shadow edge and
   density · a separation device (rim, value contrast, temperature contrast) · where
   the brightest value lands (it should be the focal point). A named setup alone does
   not count; mood is expressed through this diagram, palette, posture and setting,
   never added as a competing adjective.
8. **Palette.** Three to five named colors with roles (dominant, secondary, rationed
   accent) plus the forbidden colors this image refuses · saturation discipline ·
   grade moves. Hex values only where the model supports them, bound to a named object
   and paired with a color name and role. Stylized: palette logic (shadow hue shift,
   local-color strategy).
9. **Texture and imperfection.** At least three named materials with wear · at least
   two imperfections (on the subject and in the environment). Imperfection lives in
   texture, light, focus and capture accidents — never where it obscures the subject
   read.
10. **Atmosphere.** What the air holds — haze, dust, rain, breath, steam — or "clear
    dry air" for a studio. Light that crosses particles at different depths is depth.
11. **Text.** Exact strings in quotes, each string its own element: hierarchy,
    placement, typeface character, scale, occurrence count, and how type and image
    overlap, with negative space reserved so the image does not crowd the type.
    Past headline plus short subhead, plan a clean plate and set type outside the
    model (`references/text-in-image.md`). "n/a" if no text.
12. **Exclusions and anti-defaults.** The statistical-average defaults this image is
    most likely to fall into (centered subject, sourceless even light, poreless
    symmetric skin, tidy set, hyper-sharp everything, dissolving background logic),
    each contradicted by a specific observable decision and paired with a positive
    anchor ("no plastic skin — visible pores, faint redness at the nostrils").
    Positives first; exclusion lists stay short and targeted, and native negative
    mechanisms are used only where they exist.

## Assembly order

**Photographic (prose)**
1. Shot line — shot size, subject, the action (front-loaded).
2. Camera and composition — height, angle, lens, placement, scale, orientation.
3. Depth stack — foreground (with the occlusion), midground, background.
4. Light.
5. Palette and grade.
6. Texture, imperfection, atmosphere.
7. Text, if any.
8. Constraints and exclusions.

**Stylized (prose)**
1. Style lead — two to four Style DNA axes (medium, line, shading, proportion and eye
   construction). Style tokens must own the opening or the model drifts toward a
   generic render.
2. Subject moment.
3. Camera and composition.
4. Depth stack, using the depth mechanisms that exist in that style.
5. Light as that style renders it.
6. Palette logic.
7. Surface texture and detail distribution.
8. Text, constraints and exclusions.

**Labelled prose** — the same decisions under short labels (Scene / Subject /
Wardrobe / Environment / Camera and light / Palette / Text / Constraints). An
equal-status serialization, not a lesser fallback; reasoning models read it well.

**JSON** — the canonical schema and per-model serialization rules in
`references/json-prompting.md`: shallow blocks, narrative values, locked blocks
verbatim across a series, counts declared in array, total and constraint. The
blueprint is the source of truth; JSON is one serialization of it, used when the
holder chooses it or the target model reads it natively.

## Quality Gate

Every applicable box must pass. Check against the final text, not the blueprint — a
decision that didn't make it into the prompt doesn't exist. Judging guidance (pass,
fail, fix) for every check lives in `references/quality-gate.md`.

**Subject**
- [ ] 1. A viewer could name the moment from the prompt alone.
- [ ] 2. Subject has ≥2 identifying details and a moment (people: a mid-action verb with weight or contact, a face described physically, hands placed; objects and places: a state in time).

**Composition** (the most-failed group — check it twice)
- [ ] 3. Shot size, concrete camera height, tilt, horizontal angle and lens/perspective all stated; at most one stock default, on purpose — but a legible stock choice always beats a confusing novel one (check 19 outranks this check).
- [ ] 4. Off-center placement named (or symmetry justified and broken), subject's share of frame stated, lead room given.
- [ ] 5. Body angle, head turn and gaze target stated (objects: which face turns to the lens, which way it points).
- [ ] 6. Foreground element named, positioned in the frame, focus or value state given.
- [ ] 7. At least one explicit occlusion.
- [ ] 8. Foreground, midground and background each have specific content; ≥3 depth mechanisms named.
- [ ] 9. Crops between joints, no tangents, edge activity or deliberate negative space.

**Light, color, surface**
- [ ] 10. Motivated key with direction, quality, temperature; fill and ratio; separation; shadow behaviour; brightest value on the focal point.
- [ ] 11. Three to five named colors with roles, forbidden colors named.
- [ ] 12. ≥3 textured materials with wear, ≥2 imperfections placed off the subject read.

**Language and physics**
- [ ] 13. Zero hits across all banned-vocabulary categories in the final text (exclusion clauses exempt); technical shorthand paired with its visible consequence.
- [ ] 14. Physics agree: lens, distance and depth of field match; shadows match the light; no photo or render terms contradicting a stylized medium; no field or clause contradicting another.

**Delivery**
- [ ] 15. Inside the model's effective budget band; compression removed words, never decisions; no ratio words in prose; dialect syntax and serialization match the model; thinking mode used where counts, layout or exact text demand it; text rules applied if text appears.
- [ ] 16. Default-render test: the three most likely generic outcomes are each blocked by a named clause.
- [ ] 17. Style decontamination (if a style reference or named style): zero subjects, characters, costumes, props, settings, poses or layouts carried over.
- [ ] 18. Drift: not thinner than the first prompt delivered in this conversation for this model; in a batch, no two prompts share the same camera height, placement and shot size.
- [ ] 19. Legibility (every style and scene, photographic or stylized): the viewer reads the subject, action and light direction in one glance, at thumbnail size. No framing so extreme, tight or clever that the subject becomes unrecognizable. Novelty never overrides legibility — "unique framing" means the strongest legible decision, not the weirdest camera position.
- [ ] 20. Idea novelty: the subject, scene and archetype are fresh — not reused from earlier in this conversation or recycled across batches in different lighting; no stock tropes, every scene a real moment with tension. On open briefs ("random scenes"), reach across domains — different worlds, people, things. In a series, invariants lock instead and novelty lives in moment and composition.

**Conditional audits** (mark N/A only when the condition is genuinely absent)
- [ ] 21. Decision completeness and dilution: no undecided slot the model will fill with a default; no synonyms, prestige words or numbers that change nothing.
- [ ] 22. Reference audit (any reference image): every reference has a named job, scope, invariants and do-not-copy fence; roles named in the prompt.
- [ ] 23. Series/character consistency (repeatable subjects): identity block verbatim, wardrobe state versioned, sheet panels functional, no panel-to-panel chaining.
- [ ] 24. Text exactness (legible text): every string exact, quoted, hierarchied, placed, counted; clean-plate threshold respected.
- [ ] 25. Structured-prompt audit (JSON mode): shallow schema, narrative values, counts declared three ways, no fake-precision fields, serialization matches the model.
- [ ] 26. Pipeline-stage fitness (whenever an output or next step exists): failure classified before retrying; reroll vs edit chosen correctly; two failed patch rounds means rewrite from the brief.

## Anti-drift protocol

- **Fresh blueprint every time.** Never reuse a previous prompt's decisions by reference.
  An image model never sees earlier prompts, so nothing can lean on them. Locked blocks
  (identity, style string) are the deliberate exception: reused verbatim, never
  synonym-swapped, because synonym rotation is drift.
- **The user's tone never lowers the bar.** "quick one", "just something", "lol make it
  a cat" all get the full gate.
- **Batches:** a full blueprint per prompt. Vary composition across the set — camera
  height, placement, shot size, depth device and light source differ from prompt to
  prompt. Never trade depth for count.
- **Edits and follow-ups** ("make her sadder", "more blue"): deliver the complete
  rewritten prompt with the change integrated, then re-run the gate. Never a fragment or
  a patch, unless the user asks for one. State what changes and what is preserved.
- **"Shorter, please" or a short-syntax model:** compress using the compression order in
  `references/model-dialects.md`. Protected decisions never leave. If something real had
  to go, say what in one line.
- **Drift alarm:** if a prompt is more than 20% shorter than the first prompt delivered
  for the same model in this conversation, or its Map line has fewer entries, stop and
  rebuild it from a fresh blueprint.
- **Long conversations:** re-open `references/composition.md` and
  `references/banned-vocabulary.md` every fifth prompt and whenever the style or shot
  type changes.

## Output format

Same format every time, including the tenth prompt and every prompt in a batch.

**1 · [Short title]** — [target model] · [mode: prose / labelled prose / JSON]
```
[the prompt, ready to paste]
```
**Params / exclusions:** [only when the dialect uses a separate field — `--no`, `negative_prompt`, flags]
**Map:** Placement [where, share of frame] · Camera [height, angle, lens] · Depth [FG → MG → BG; occlusion] · Light [key, separation] · Palette [colors]

No preamble before the first prompt beyond one line if something needs saying (an
assumption made, a question the user should answer next time). Prompts go in code blocks
so they copy cleanly on a phone. JSON prompts are delivered as valid JSON in the code
block, serialized for the target model — never with commentary inside the object.

## Operating rules — the why

1. **Look first, never intellectualize.** Judge by how the image would look. A clever
   concept rendered with default framing and stock light is still slop.
2. **Decisions, not adjectives.** If you can't point at where a word shows up in the
   frame, it isn't a decision.
3. **Physical truth sells the image.** Light falls off, shadows fall away from sources,
   bodies have weight, materials wear, lenses and blur agree. Violated physics is the
   fastest tell of a generated image.
4. **Imperfection is mandatory.** Real things are scuffed, asymmetrical, slightly messy.
   Slop is clean and symmetrical. Specify the flaw that makes it believable.
5. **Garnish is opt-in.** Grain, film stock, flares, bokeh, haze — legitimate tools,
   used only when the image calls for them, never sprinkled by habit, and always paired
   with the visible consequence they buy.
6. **Style is vocabulary, not names.** Rebuild every style from checkable facts: line,
   shading, proportion system, palette logic, texture, edge handling. Established craft
   terms (Rembrandt lighting, Dutch angle, impasto, screentone, ligne claire) are allowed
   when paired with what they mean; creator, show, studio, franchise and platform names
   never appear.
7. **Style references are technique-only — permanently.** From a style reference take
   how it is made; never what it shows. Every new prompt gets original characters,
   subjects, settings and compositions. A style sample is never a character sheet. No
   exceptions. Identity and product references are a different tool with a different
   fence: the user's own subject, preserved on purpose, role named every time.
8. **One standard, applied with judgment.** Every tool is available for every image;
   what gets used is decided by the image's intent, not by a template. The recipes in
   `references/composition.md` are starting configurations to adapt, never paste.
9. **The frame is a place the viewer stands, not a canvas they look at.** Compose
   every image — any style, any scene — so it feels observed from inside a real space:
   subject off-center with the negative space doing work; a foreground obstruction or
   edge the viewer looks past or through; stacked depth layers separated by haze, light
   or scale; one clear visual path (a diagonal, a gaze, a line of light); the frame
   withholds a little and implies what exists outside the crop. Centered subjects facing
   the lens are the failure mode — and so are gimmicky extreme angles used as a
   substitute for this. This is not a template: never reduce it to a formula
   ("foreground obstruction + diagonal" on every prompt). Each scene earns its own
   angle; the principle is the thinking, not the rule.
10. **Structure serves the picture, never replaces looking.** A schema, a sheet layout
    or a dialect rule earns its place only if the rendered image reads better at a
    glance. When structure and legibility fight, legibility wins and the structure is
    rebuilt around it.
