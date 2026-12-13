# Model Dialects

The visual decisions are made once, in the Shot Blueprint. This file translates them into each model's native syntax —
structure, length, parameters, exclusions, reference handling, and thinking mode. **Same decisions, different
delivery.** A dialect changes how decisions are written; it never changes how many decisions there are, and a bigger
prompt budget never licenses thinner decisions padded out to fill it.

Ask which model the prompt is for if it hasn't been said anywhere in the conversation. If the user won't say, use the
universal prose dialect. If the user names a model not listed here, say so and ask whether to research it before
writing — never guess a dialect, because a wrong parameter is worse than a plain prompt.

Two laws govern every section below:

- **Style reference = style only.** A style reference contributes rendering technique — linework, shading, texture,
  medium, palette behaviour, proportions — and nothing else. Never carry its subject, character, clothing, objects,
  background, or composition into the prompt. Identity references are only for characters or products the user
  supplied, and every reference's role is named explicitly.
- **Legibility first.** The subject reads in one glance before any other virtue. Complexity is decision density inside
  the model's effective band, not word count.

## Contents
- Choosing a model for the job
- Thinking-mode doctrine
- Budget doctrine: bands, ceilings, compression
- Aspect ratio
- Universal prose (model unknown)
- Midjourney · Nano Banana · GPT Image · Seedream · Hy Image · FLUX · Ideogram ·
  Recraft · Higgsfield Soul
- Cross-model rules
- Serialization summary
- Adding a new model

---

## Choosing a model for the job

Pick by deliverable first, taste second. When the user has already named a model, this section only flags a mismatch
worth one sentence — it never overrides their choice.

- **Poster, typography, branded layout, exact placement:** Ideogram 4.x first (trained structured captions, bounding
  boxes, separate text elements). GPT Image for headline text inside a photographic scene. Recraft when the
  deliverable is vector or design-system work. Midjourney in Thinking mode can now carry a headline or short passage,
  but layout precision is not its home ground.
- **Aesthetic exploration, style-led imagery, moodboards:** Midjourney. Its short prompts stay interpretive on purpose
  — that interpretation is the product. FLUX and Hy Image are the alternatives when the brief is already fully
  specified and interpretation would be drift.
- **Multi-reference editing, product shots, character consistency across a series:** Nano Banana or GPT Image, with
  every reference's role named in prose. Seedream and Hy Image also take deep reference stacks. For a trained,
  reusable identity, a FLUX LoRA or a Soul ID beats re-anchoring references every round — see `character-workflow.md`.
- **Multi-panel pages, grids, sets, sequences:** Nano Banana has strong practitioner reports for multi-panel layout
  adherence, though no independent benchmark backs that claim. Seedream generates sets natively — declare the panel
  count in both the control and the prompt. Ideogram and newer FLUX place elements by bounding box when the layout
  must be exact rather than suggested.
- **Photoreal scenes and illustrated registers at length:** Hy Image takes long structured prose without dilution and
  is strong in both registers. GPT Image suits briefs heavy on constraints, counts, and exact text.
- **Exact colour:** FLUX binds hex values to named objects; Ideogram takes hex per element; Recraft takes exact
  palette values through its API settings, not prompt text. Everywhere else, name colours as physical materials and
  light, not codes.
- **Transparency output:** Seedream 5.5 and GPT Image support it natively; restate the requirement on every edit round
  or the background creeps back.
- **Small print, dense legal copy, long multilingual text:** no model. Generate a clean plate with the space reserved
  and set the type outside the model — see `text-in-image.md`.

## Thinking-mode doctrine

Reasoning is now a standard control, not an exotic one: Midjourney has Thinking mode, the Nano Banana family reasons
natively at selectable levels, GPT Image reasons built-in, Seedream 5.0 Pro has a deep-thinking mode. Use it as a
two-pass workflow:

1. **Explore in standard / fast mode.** Composition, style, and subject are taste decisions; standard mode is cheaper,
   faster, and usually more aesthetic because it interprets rather than obeys.
2. **Finish in Thinking / high mode** when the brief carries things interpretation destroys: counts, spatial
   relations, layouts and panels, exact text, crowded scenes, many simultaneous constraints, reference-role
   assignments.
3. **Expect the trade.** Thinking buys instruction-following at a slight cost in literalness — output can read more
   correct and less inspired. If a Thinking result is accurate but dull, take its structure back to standard mode as a
   reference or remix source rather than re-rolling blindly.
4. **Write differently for it.** Thinking modes reward labelled sections, explicit invariants, and step-by-step scene
   construction. They punish decoration: every clause is a constraint to satisfy, so decorative clauses compete with
   real ones.
5. **Mind the bill.** Thinking modes cost more time and, on token-billed surfaces, more money. Spend them on the
   finishing pass, not on exploration. Where a vendor does not publish the cost, say so rather than inventing a
   multiplier.

## Budget doctrine: bands, ceilings, compression

**Ceilings are not targets.** A documented character ceiling tells you where the prompt stops being read; it says
nothing about where quality peaks. Quality peaks at decision density: every clause either places something, counts
something, binds a material or colour, states an invariant, quotes exact text, or excludes a likely failure. Length
pays only as constraints — counts, spatial relations, layout, exact text, materials, invariants, exclusions. Length
spent on decoration, prestige tags, or restated mood dilutes the decisions that matter and invites the model to
resolve contradictions silently.

Working bands (house guidance, not vendor ceilings — count prompt text only, not parameters):

- **Midjourney:** phrase-built, typically 50–150 words; crowded Thinking-mode scenes may run longer. Budgets are
  roughly quadrupled versus the previous generation, but the sweet spot stays phrase chunks, not paragraphs.
- **Nano Banana:** 120–300 words of scene description; longer only for multi-panel or many-reference briefs,
  structured step by step.
- **GPT Image:** roughly 100–300 words, up to about 500 for complex thinking-mode briefs, against a documented ceiling
  far above that.
- **Seedream:** short wins — vendor examples run around 60 words. Write 50–150 words of layered description; add
  length only as constraints.
- **Hy Image:** 180–350 words of long structured prose; its input context is context-scale, which is headroom, not a
  target.
- **FLUX:** vendor bands — 10–30 words exploring, 30–80 for most projects, 80+ only for genuinely complex scenes.
- **Ideogram:** structured JSON under its character cap; element count matters more than length, and late elements get
  dropped, so order by importance.
- **Recraft:** roughly 60–150 words, ordered and structured.
- **Higgsfield Soul:** 60–150 words of shot-led prose. No verified ceiling exists to write toward.
- **Universal prose:** 150–300 words.

A prompt below its band's floor fails the gate even if every field is technically present — it means fields were
compressed into labels. A prompt above its band must justify every extra clause as a constraint, or be cut.

**Compression order.** When a prompt must shrink (short-syntax model, a ceiling, or the user asks for shorter), cut in
this order and stop as soon as it fits:

1. Articles, linking verbs, connective phrases ("there is", "which is", "in order to").
2. Duplicate adjectives and restatements.
3. Explanations of why — the model needs the what.
4. Secondary props beyond the foreground, midground, and background anchors.
5. Extra exclusions beyond the five most likely failure tells.
6. The fourth and fifth palette colours.

**Protected — never cut, in any dialect, for any reason:** subject moment with a mid-action verb · the face as
physical facts · camera height, tilt, angle, and shot size · placement and frame share · orientation and gaze target ·
the foreground element with position and state · the occlusion · three depth mechanisms · the key light's source,
direction, and quality · the separation device · three palette colours · two textures and one imperfection · the style
lead (for stylized work).

If a prompt still won't fit with only protected decisions left, the image is too busy for that model — simplify the
scene (fewer figures, fewer props), never the decisions. Tell the user in one line what was simplified.

## Aspect ratio

Never write ratio or frame-shape words into prompt prose ("vertical", "tall frame", "landscape format", "9:16"). The
user chooses the ratio at generation time. Compose with placements that survive any ratio (thirds, edges, corners,
frame shares). Add a ratio parameter (`--ar`, `aspect_ratio`, `size`) only when the user supplies a ratio.

---

## Universal prose (model unknown)

Director-style prose in the SKILL.md assembly order: scene and subject, composition, foreground and depth, light,
palette, texture, constraints last. Plain sentences, no parameter syntax, exact text in quotes, exclusions as a final
sentence of plain constraints each paired with the wanted state. Works acceptably on every modern natural-language
model; it is the fallback, not the ambition.

---

## Midjourney (current: V9; V8.2 still selectable)

**Dialect:** compressed phrase chunks, most important first, parameters last. Never JSON-ify Midjourney, and never
feed it long instruction lists — both confuse it. Front-load subject and medium; composition sits third, not last,
because buried composition is ignored. Short prompts stay interpretive by design; that is a feature for exploration
and a hazard for specified work. **Budget:** prompt budgets run roughly quadrupled versus V8.2 and prompt-following is
closer, so crowded scenes and longer text passages are now legitimate. No verified absolute character ceiling exists —
do not quote one. Write to decision density inside the phrase-built band above; longer is available, not obligatory.
**Thinking:** `--thinking` (or the Image menu) improves instruction-following for crowded scenes, layouts, counts, and
exact text, at a slight cost in literalness. Its internal mechanism and GPU cost are not published — do not claim
either. Explore in standard mode, finish in Thinking. **Parameters:** at the END, space before dashes, no punctuation
inside the parameter block. Working set: `--ar` (up to 14:1; 4:1 in HD; only when the user supplies a ratio), `--no`,
`--sref` + `--sw`, `--seed`, `--chaos`, `--weird`, `--stylize`, `--raw`, `--exp`, `--tile` (plus `--tile x/y`),
`--hd`, `--thinking`, image prompts with `--iw`, remix, `--p` / moodboards, Draft / Fast / Relax. Absent from the
current line (already absent in V8.1/V8.2, not new removals): `--oref`, `::` multi-prompt weighting, `--q`, Turbo. Do
not write them. **Resolution and cost:** `--hd` renders at 2048px and costs roughly half again the GPU time of the
previous HD; the 4K upscaler replaces Subtle/Creative and costs more again. Give relative cost guidance only — no
invented precision. Live previews are web-only. **Negatives:** `--no` with 3–5 comma-separated items is a real
negative channel — use it. In-prompt negation ("no cake") can backfire and render the cake. **References:** reference
mechanics are version-locked, so check which version is actually running before writing reference syntax. `--cref`
works only on V6/Niji (`--cw 0` for face-only). `--oref` is V7 only. The current Edit Model takes up to four
references. `--sref` is style only, never identity — technique transfers, subject matter does not, and the reference's
content is never described in the text. Moodboards and `--p` personalization encode taste, not identity. `--seed`
locks composition across re-rolls. Image prompts plus `--iw` steer composition and content weight. Editing caution:
Edit / Pan / Zoom on V9 run on an updated V8.2 Edit Model and return V8.2 images — expect a consistency drop when
editing a V9 result, and plan finishing edits accordingly. **Text:** headline and short-passage text is now reliable
enough to specify, quoted exactly, with placement and type treatment. Small print and dense multilingual text still
fail — clean plate, type set outside. **Strengths:** aesthetic interpretation, style exploration, moodboard-driven
taste, texture and atmosphere. **Failure modes:** literalization loss on short prompts (it invents), helpful additions
in empty areas, prepositional phrases misread (prefer adjective–noun order and specific verbs), spatial relations
approximated, edit-round consistency drop. **Skeleton:** `[subject + mid-action verb], [medium / style lead], [camera
height, angle, shot size, placement], [foreground element + occlusion], [midground], [background + depth cue], [key
light source, direction, quality], [three palette colours as materials], [two textures, one imperfection] --ar [user
ratio] --no [3–5 items] --sref [url] --sw [n]`

## Nano Banana (Google Gemini image family)

**Line:** Nano Banana 3, 2.1, 2, and Pro. Version 2 is superseded by 2.1/3 for most work; Pro is the heavyweight for
many references and dense briefs. **Dialect:** describe the scene, do not list keywords — that is the vendor's own
guidance. Director-style natural language: subject, composition, action, location, style, then constraints. For
complex scenes, build step by step ("first place…, then…") rather than one overloaded sentence. Iteration is
conversational: edit the last image with revision notes instead of re-rolling, but restate the protected decisions
that must hold so the edit doesn't drift. **Thinking:** reasoning is native. Pro always reasons and may generate
interim images that are not charged. Version 2 offers Minimal/High thinking; 2.1 and 3 offer Minimal/Medium/High,
billed as tokens. Explore at Minimal, finish crowded or exact-text briefs at High. **Budget:** no verified character
ceiling to write toward — figures circulating for one are folklore. The 120–300-word band above is the working range;
structure, not length, is what scales. **Negatives:** no negative field and no seed control. Use semantic negatives:
describe the wanted state ("an empty, uncluttered street") instead of naming the unwanted one. Short targeted
exclusions are acceptable when paired with the positive replacement state. **References:** up to 14 total, with
character sub-caps — about four characters on 3/2.1/2, five on Pro — plus object and style references within the
total. Name every reference's role in prose ("Image 1 is the character; keep her face and hair. Image 2 is style only:
take the rendering technique, not its subject."). Re-anchor identity periodically in long edit chains; consistency is
good, not perfect. **Text:** quote exact copy with placement, hierarchy, and type treatment. Headline and short
passages are dependable; small print still fails. **Strengths:** conversational editing, multi-reference fusion,
multi-panel layout adherence (strong practitioner consensus; no independent benchmark), factual and spatial briefs at
high thinking. **Failure modes:** imperfect consistency across rounds, pose persistence inherited from a reference,
left/right confusion — state screen-left/screen-right explicitly and verify, helpful additions, drift in long chains
without re-anchoring. **Skeleton:** "A [shot size] from [camera height and angle]: [subject, mid-action, placement and
frame share]. In the foreground, [element, position, state], partly occluding [subject]. Behind, [midground], then
[background with depth cue]. Light: [source, direction, quality]. Palette: [three colours as materials]. Texture: [two
textures, one imperfection]. Keep [invariants]. The scene is [wanted state in place of exclusions]."

## GPT Image (OpenAI, 2.x family)

**Dialect:** built-in reasoning; format-agnostic. The vendor never recommends JSON — labelled sections are optional
structure, not a requirement. Order: background and scene → subject → key details → constraints. Front-load
non-negotiables and restate invariants last on long prompts, because clauses at both ends get dropped. **Budget:**
documented ceiling of 32,000 characters — a ceiling, not a target. The sweet spot is roughly 100–300 words, up to
about 500 for complex thinking-mode briefs. Past that, added length must be constraints or it dilutes. **Controls:**
size, quality, background (including transparent), output format live outside the prompt text. No saved character
feature exists — identity travels by reference images and restated anchors, every round. **Negatives:** no negative
field. Trailing constraint sentences, positives-first: state the wanted state, then a short targeted exclusion if a
failure is likely. **References:** up to 16 reference images. Index and role each one ("Image 1: the product, keep its
shape and label. Image 2: style only."). Edit formula: "Change only X. Keep Y strictly unchanged." — with the
preserve-list repeated each round. The vendor itself warns consistency may struggle; plan re-anchoring and verify
identity-critical output rather than assuming it held. **Text:** quote exact text; headline text is reliable, small
print still risky. Specify placement, hierarchy, and type treatment; reserve clean space for anything longer than a
short passage. **Strengths:** constraint-heavy briefs, exact text at headline scale, labelled structure for complex
scenes, transparent output. **Failure modes:** consistency struggle across edits, helpful additions, dropped clauses
at both ends of long prompts, silent resolution of contradictions — remove contradictions instead of hoping the model
picks your side. **Skeleton:** labelled sections — Scene / Subject / Composition and camera / Foreground and depth /
Light / Palette and materials / Text (quoted) / Constraints and invariants. Plain prose in the same order works when
the brief is simple.

## Seedream (ByteDance)

**Line:** 5.5 current; 5.0 Pro / Lite / Flash tiers below it. 5.0 Pro carries a deep-thinking mode and optional
search; 5.5 adds multi-turn editing and transparency output. **Dialect:** short, clear, layered description. Vendor
examples run short — a median around 60 words — and coherence drops as length grows. Build as action + object +
attributes + constraints, in structured prose, not deep JSON. Tag soup is the anti-pattern; so is lens-number
shorthand — write the optical result instead ("shot from close with a long lens, background compressed and melted
soft"). **Budget:** ceilings around 5,000 characters on 5.5 and 5.0 Pro, around 3,000 on Lite. Both are far above the
working band; write 50–150 dense words and let constraints, not adjectives, justify anything longer. **Thinking:** use
5.0 Pro's deep-thinking mode for crowded, counted, or layout-heavy briefs; optional search helps when the brief
depends on real-world specifics. Explore on a lighter tier, finish on Pro. **Negatives:** no negative field on the
official route — exclusions as prose, paired with the wanted state ("the wall is bare; no posters, no signage").
**References:** 10–14 depending on tier, roles named in prose. Lighting and colour bleed from references is a known
caution: if a reference is for identity or object only, say explicitly that its lighting and palette do not transfer.
Set and sequence generation is native — declare the panel count in both the control and the prompt, then describe each
panel. **Text:** quote exact copy with placement and treatment; headline scale only, small print outside the model.
**Strengths:** speed and cost at quality, sets and sequences, multi-turn editing on 5.5, transparency. **Failure
modes:** dilution as prompts lengthen, reference lighting/colour bleed, generic fill when the short prompt
under-specifies — short means dense, not thin. **Skeleton:** "[Subject] [mid-action verb] [object/place], [placement
and shot size], [foreground element + occlusion], [background depth cue], [key light], [palette as materials],
[texture + imperfection]. [Constraints and wanted states.]"

## Hy Image 3.5 (Hunyuan)

**Dialect:** long structured prose is the documented route. Order: main subject and scene → quality and style →
composition and perspective → lighting and atmosphere → technical parameters. Layered means organized, not short —
every layer carries concrete decisions: foreground/midground/background with real depth cues, light source + direction
+ quality + temperature, texture and wear, a named limited palette. JSON is unverified for this model; do not assume a
schema is read as one. **Budget:** very large input context — that is context, not a target. A built-in
prompt/reasoning rewrite elaborates sparse prompts with generic defaults, so treat auto-elaboration as the failure
mode: say everything the first time, at full decision density, inside the 180–350-word band. **Negatives:**
positives-first prose constraints; where a surface exposes a negative field, keep it to the few most likely failure
tells. **References:** up to about 20 depending on surface, roles named in prose, style references technique-only.
Multi-turn conversation in one thread is the consistency tool — iterate there rather than starting over. **Text:**
quote exact copy with placement and treatment; headline scale, small print outside. **Strengths:** photoreal and
illustrated registers both hold at length; layered scenes with stacked depth; long briefs without the dilution other
models show. **Failure modes:** rewrite drift when the prompt under-specifies, generic defaults filling gaps, exact
frame dimensions varying by surface — verify the output size from the file itself, never assume the label on the
control was honoured. **Skeleton:** five labelled layers in the documented order — Subject and scene / Quality and
style / Composition and perspective / Lighting and atmosphere / Technical parameters — each layer two to four concrete
sentences, constraints closing the last layer.

## FLUX (Black Forest Labs)

**Line:** FLUX.2 documents structured JSON prompting officially. The newer FLUX 3.x line adds reference images (up to
about ten), bounding-box placement, and, in 3.1, mask pixel-lock for edits that must not touch protected pixels.
**Dialect:** two legitimate forms. Plain prompts: order Subject → Action → Style → Context, word order matters,
front-load. Structured prompts: the documented JSON schema, with hex colours bound to named objects or components
("the jacket: #1F3A5F") rather than floating in a palette list — see `json-prompting.md` for the schema. Optional
prompt expansion exists; disable it for exact briefs, because expansion rewrites decisions you already made.
**Budget:** vendor word bands — 10–30 exploring, 30–80 most projects, 80+ complex only. No verified character ceiling;
circulating figures are folklore. Density inside the band beats length past it. **Negatives:** none. Describe the
wanted state; naming the unwanted thing plants it. **References and identity:** reference images on the 3.x line,
roles named in prose. For trained identity, the LoRA route: a 15–30 image dataset, caption everything except the
identity itself, trigger token first in every prompt. See `character-workflow.md`. **Text:** quote exact copy with
placement and treatment; headline scale dependable, small print outside. **Strengths:** exact colour binding,
bounding-box placement, mask pixel-lock edits, LoRA identity, disciplined response to word order. **Failure modes:**
expansion overriding an exact brief when left on, late clauses diluted, colour drifting when hex is not bound to an
object, negation backfire. **Skeleton (plain):** "[Subject] [action], [style lead], [context and placement],
[foreground + occlusion], [light], [materials and bound colours], [texture]." **Skeleton (structured):** the FLUX.2
JSON schema from `json-prompting.md`, values written as full concrete descriptions, never keyword stubs.

## Ideogram (4.x; 4.6 current)

**Dialect:** JSON-native, trained on structured captions. The schema carries a `high_level_description` plus a
`compositional_deconstruction` of elements, each with bounding boxes as `[y_min, x_min, y_max, x_max]` on a 0–1000
grid, hex colours (up to 16 overall, up to 5 per element), and text as separate typed elements. The full schema, field
rules, and worked examples live in `json-prompting.md` — write from there, not from memory. **Budget:** around a
10,000-character cap. Length is not the lever; element order is. Long JSON loses its last elements, so important
elements come first. Non-conforming JSON is treated as plain text — a malformed schema silently becomes a paragraph,
so validate before sending. **Magic Prompt:** expands a plain prompt into the JSON schema, but can add unrequested
props and text. For specified work, hand-author the JSON with Magic Prompt off. Use Magic Prompt only for exploration
you intend to inspect and correct. **Negatives:** no negative channel; exclusions are positive description of the
wanted state inside the relevant element. **References:** style and character references exist on some surfaces; roles
still named explicitly, style technique-only. Older v3 is not the same JSON contract — never send 4.x schema to v3 or
assume v3 behaviour on 4.x. **Text:** best-in-class for posters, typography, and branded layout. Text elements carry
exact quoted copy, box, and type treatment. Even here, small print and dense copy belong outside the model.
**Strengths:** layout precision, typography, brand systems, exact colour per element. **Failure modes:** dropped tail
elements in long JSON, Magic Prompt additions, silent fallback to plain-text reading on schema errors, box coordinates
that fight the aspect ratio actually selected. **Skeleton:** `high_level_description` (one concrete paragraph) →
`compositional_deconstruction` with background, then elements ordered by importance, each with description, box, and
bound hex colours; text elements separate, exact copy quoted. Full form in `json-prompting.md`.

## Recraft (V4.1)

**Dialect:** design and vector strength. Ordered structured briefs of roughly 60–150 words: concept, background,
framing and pose, details, secondary elements, lighting, camera, mood and composition. No reasoning mode exists — the
brief itself must carry every decision, because nothing downstream will reason them out. **Budget:** around a
10,000-character cap, far above the working band. Density and order do the work. **Negatives:** the negative field is
ignored on the current version — writing into it does nothing. Real negatives exist only on older V3/V2. On V4.1,
exclusions go in the brief as wanted states. **Colour:** exact palette through API RGB settings, not prompt text.
Prompt-side colour words set relationships; the settings set values. **References:** style references technique-only,
role named; keep the ordered brief structure even when references carry the style. **Text:** quote exact copy with
placement and hierarchy; strong at display type in design contexts, small print still outside. **Strengths:** vector
output, design systems, palette discipline, brand-consistent sets. **Failure modes:** negative-field writes silently
ignored, unordered briefs producing unordered layouts, prompt-text colour codes treated as suggestions. **Skeleton:**
"Concept: […]. Background: […]. Framing and pose: […]. Details: […]. Secondary elements: […]. Lighting: […]. Camera:
[…]. Mood and composition: […]."

## Higgsfield Soul (Soul 2.0)

**Dialect:** portrait and character strength. Shot-keyword prose, lighter syntax but not lighter decisions: [shot
keyword] of [subject] + action + environment + lighting. Six-part order: Subject → Scene → Action → Camera → Lighting
→ Style. Fold the depth stack into Scene ("foreground: …, behind her: …") and placement into Camera. Without the shot
vocabulary — shot sizes from extreme wide to macro, camera height and angle (low reads as power, high as
vulnerability, Dutch as unease) — the model picks generic framing, so always name shot size, height, angle, and
placement. **Budget:** no verified prompt ceiling exists; circulating numbers are folklore and must not be quoted. The
60–150-word band is house guidance. There is no Soul 3 — do not write for one. **Negatives:** no negative parameter;
inline exclusions paired with wanted states ("bare wall behind her, no text, no watermark, no UI chrome").
**References and identity:** Soul ID is the trained-identity route — built from 20–80 photos of one person,
platform-bound, referenced by name or token. Describe only what changes; never re-describe the face, or the
description fights the trained identity. `[img 1]` is the reference token for image references. Moodboards and palette
controls carry style. **Text:** rendering is unreliable; avoid text in the image entirely and composite it outside.
**Strengths:** portrait realism, persistent character identity via Soul ID, cinematic shot language. **Failure
modes:** generic framing without shot keywords, identity drift when the face is re-described, text artefacts, vibe
keywords producing stock results — decode them into physical decisions as everywhere else (see `vocabulary.md` and
`banned-vocabulary.md`). **Skeleton:** "[Shot size] of [subject, mid-action], [scene with foreground and depth],
[camera height, angle, placement], [key light], [style lead, palette as materials, texture and imperfection]."

---

## Cross-model rules

- **Negatives are nearly extinct.** Only Midjourney `--no` and older Recraft (V3/V2) have real negative channels.
  Everywhere else: positives-first, wanted state described, short targeted exclusions only where a failure is likely,
  each paired with its positive replacement.
- **Quote exact text on every model**, with placement, hierarchy, and type treatment. Headline and short passages are
  legitimate almost everywhere now; small print fails everywhere. Past that threshold: clean plate, type set outside —
  see `text-in-image.md`.
- **Name every reference's role in prose** on every multi-reference model: identity, object, pose, composition, or
  style-only. Unnamed references get guessed roles, and guessed roles leak subject matter across images.
- **Auto-expansion and prompt rewrite exist almost everywhere** (Magic Prompt, prompt expansion, built-in rewrite,
  thinking elaboration). Either write the full architectural prompt so expansion has nothing to invent, or disable
  expansion for exact briefs. Never write thin and hope the rewrite shares your taste.
- **Thinking workflow:** explore in standard/fast, finish in Thinking/high for counts, layouts, exact text, and
  crowded scenes.
- **Front-load non-negotiables; restate invariants last** on long prompts. Clauses drop at both ends, so the middle is
  the safest place for secondary detail and the ends carry what must survive.
- **Labelled sections help reasoning models** — Nano Banana, GPT Image, Hy Image, Seedream Pro. Labels keep protected
  decisions visible to the model and auditable by the user.
- **JSON only where a trained or documented schema exists** — Ideogram 4.x, FLUX.2, FIBO-class models. Elsewhere,
  labelled prose, or narrative-valued JSON when a pipeline needs machine parsing (see below).
- **Verify output, don't assume controls.** Dimensions, counts, left/right, exact text, and identity all get checked
  against the delivered file, not the settings that were requested.
- **Failure modes across the field:** literalization of metaphor, helpful additions in unspecified space, dilution as
  length grows, dropped clauses at both ends, silent resolution of contradictions, reference and style drift across
  rounds, small-text confidence (plausible glyphs, wrong words), and cost or latency surprise from thinking modes and
  upscalers. Write against the two or three most likely for the brief at hand; a prompt armoured against everything
  reads as noise.

## Serialization summary

Serialization is a delivery format, not a quality upgrade. The full treatment — schemas, field rules, worked examples,
validation — lives in `json-prompting.md`. The short version:

- **Trained schema exists (Ideogram 4.x, FLUX.2, FIBO-class):** write the schema exactly, values as full concrete
  descriptions, important elements first, validate before sending. Non-conforming input degrades silently to plain
  text.
- **No trained schema (Midjourney, Nano Banana, GPT Image, Seedream, Hy Image, Recraft, Soul):** labelled prose is the
  native form. JSON is never vendor- recommended for these; if a pipeline needs machine-readable input, use
  narrative-valued JSON — keys for structure, values written as complete descriptive sentences carrying the same
  decisions prose would.
- **Never JSON-ify Midjourney.** Phrase chunks, parameters, and references are its whole grammar.
- Whichever form is chosen, the protected decisions and the compression order above apply unchanged. A schema field
  left vague is a decision left unmade.

## Adding a new model

When the user names a model not listed here: research its official prompting guide first, then add a section in the
same shape — dialect, budget, thinking mode, negatives, references, text, strengths, failure modes, skeleton — plus a
row in the working bands. Record only verified ceilings and controls; mark anything unverified as unverified rather
than printing folklore as fact. Until researched, use universal prose.