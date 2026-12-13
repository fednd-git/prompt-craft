# JSON / Structured Prompting

JSON prompting is not a second craft. It is the Shot Blueprint with the field names left
visible. The decisions are identical — subject moment, camera, placement, depth stack,
light, palette, texture, text, exclusions — and every law in `SKILL.md` applies unchanged:
legibility first, novelty never overrides it, the frame is a place the viewer stands, zero
banned vocabulary, composition early. A schema full of thin values is a thin prompt with
braces around it.

Complexity is decision density and attribute binding inside the model's effective budget —
how many distinct visual decisions are made, and how clearly each attribute is attached to
the entity it belongs to. It is not field count and not word count. A 40-field schema of
labels ("natural", "centered", "cinematic") decides less than eight fields of narrative.
Ceilings — token limits, palette slots, element counts — are walls, not targets.

**Style references stay technique-only in every format.** A reference extracted into JSON
yields rendering technique — line, shading, proportion system, palette logic, texture,
edge handling — never its characters, faces, hair, clothing, poses, settings, objects or
composition. Identity or product references are the one exception, and only when the user
supplies their own to preserve: name the role (`identity`, `product`, `wardrobe`,
`environment`, `style_technique`), and fence it with an explicit do-not-copy list covering
everything outside that role.

## Contents
- What JSON prompting actually is: three levels
- Choosing JSON, labelled prose, or prose
- The canonical schema
- Specialist schemas
- Spatial, colour and count discipline
- Per-model serialization
- Hybrid workflow and conversion rules
- Failure modes
- Claims not to make
- Worked example

---

## What JSON prompting actually is: three levels

"JSON prompting" names three different things. Conflating them is the source of most hype.

1. **JSON the platform or API parses.** Size, seed, aspect, reference-image roles, palette
   parameters, negative-prompt fields. Deterministic because software reads it and acts on
   it before the model sees anything. This is configuration, not prompting.
2. **JSON the model was trained or documented to read.** Ideogram 4.x and Bria FIBO are
   built this way; FLUX.2 officially documents structured JSON. Here field names, bounding
   boxes and hex palettes carry a real contract — the model has learned what a `bbox` or a
   per-element palette means. FIBO is the benchmark for what true JSON prompting is.
3. **JSON pasted into an ordinary text prompt.** Most GPT Image and Nano Banana use. Nothing
   parses the braces. The model reads the labels semantically, exactly as it would read
   labelled prose — `"lighting":` and `Lighting:` reach it the same way. The benefit is
   real but mundane: completeness, reuse, diffing, single-variable iteration. It is not a
   hidden control API, and no controlled study shows JSON beating equivalent labelled prose
   visually on level-3 models.

The strongest honest claim: a schema forces every visual decision explicit, binds
attributes to the right entity, preserves locked blocks across a series, and makes a
one-field change auditable. On JSON-native models it additionally buys layout, palette and
text-placement control that prose cannot reliably express. Everywhere else, the same
decisions often render best as labelled prose, or as JSON whose values are rich narrative
rather than fragments.

Who actually uses it, and why:
- **Product, e-commerce and campaign pipelines** — lock product, brand and camera blocks;
  vary environment and colourway per variant.
- **Character consistency and series work** — a locked character block plus variable scene
  fields. JSON alone does not create identity; references and identity locks do that work.
  JSON keeps the anchors stable so they are not re-typed, and drifted, each time.
- **Style libraries** — a decoded Style DNA stored once, applied to original subjects.
- **Agent and API workflows** — generate, validate, diff and mutate fields programmatically;
  template a prompt from application state.
- **AI film continuity** — a camera / lighting / colour parameter sheet carried shot to shot.
- **Poster, brand and layout work** on Ideogram 4.x, where boxes and text elements are native.

## Choosing JSON, labelled prose, or prose

| Situation | Form |
|---|---|
| Exact layout, text hierarchy or palette on a JSON-native model | Native JSON |
| Series, product or character work with locked blocks | JSON brief, if the holder works in JSON |
| Agent templating, batch variants, programmatic diffing | JSON brief, if the holder works in JSON |
| Edit where preserve vs. change must be separated | JSON or labelled sections |
| Multi-panel work where panel count must hold | Structured, panels as an array |
| Atmospheric or painterly single image | Prose or hybrid |
| Exploration, finding the image | Prose — structure after the idea settles |
| Lifestyle and people scenes on non-native models | Narrative prose or labelled prose |
| Midjourney, always | Compressed phrases + parameters; JSON stays internal |

Labelled-segment prose (`Subject: … Camera: … Light: …`) is an equal-status middle path,
not a lesser fallback. On level-3 models it carries the same decisions with less syntax
overhead and no risk of the syntax being rendered. Choose it whenever the schema's value is
completeness rather than machine handling.

## The canonical schema

Five to eight top-level blocks, at most two levels of nesting. Arrays for subjects, props,
text elements, panels, palette, preserve lists and exclusions. Values are narrative phrases
— a clause a director would say — never keyword fragments. Numbers appear only where a
documented numeric contract exists: bounding boxes, palette codes, counts, proportions.
The core schema is always filled; specialist subfields appear only when they change a
visible decision. An empty or defaulted field is worse than an absent one: it looks decided.

```json
{
  "intent": "One sentence: the moment, who is in it, where the eye lands first.",
  "frame": "Shot size and subject share of frame; ratio only if the user supplied one.",
  "subjects": [{
    "identity": "Age, build, hair, one distinguishing mark; locked wording if recurring.",
    "moment": "Mid-action verb with weight and contact; hands placed, each one named.",
    "face": "Brows, eyes, mouth, jaw as physical facts; gaze target named as a thing.",
    "wardrobe": "Garments as worn — fit, material, wear — bound to this subject only."
  }],
  "environment": {
    "foreground": "Named object at a frame edge, its focus or value state, what it occludes.",
    "midground": "The subject's contact with the world — ground, furniture, cast shadow.",
    "background": "Specific content and its treatment: blur, haze, value band.",
    "props": ["Each prop with material, wear and its relationship to a subject."]
  },
  "composition": "Placement in a named third, lead room, negative space and its job, the one visual path, crops between joints.",
  "camera": "Concrete height, tilt, horizontal angle, lens or perspective, focus plane, capture medium.",
  "lighting": "Motivated key: source, direction, quality, temperature. Fill, practicals, shadow character, where the brightest value lands.",
  "palette": [{"name": "deep teal", "hex": "#14424A", "role": "dominant ground", "coverage": "most of frame"}],
  "style": "Medium and rendering technique as checkable axes — line, shading, proportion, texture. Never a name.",
  "mood": "Expressed only through observable light, palette and posture; no floating adjectives.",
  "text_elements": [{"string": "EXACT STRING", "hierarchy": "primary", "placement": "where, relative to what", "typography": "typeface character, weight, case", "colour": "named colour", "count": 1}],
  "relationships": ["Subject A holds prop B.", "Prop C occludes the lower-left foreground."],
  "constraints": ["Exclusions, each paired with its positive replacement state."]
}
```

Recurring blocks beyond the core, added when the job needs them: `task` (deliverable and
intended use — poster, product hero, storyboard panel; it steers hierarchy and copy space),
`identity_lock` / `preserve`, `edit` (operation, target, change-only, preserve), and
`metadata` (seed notes, variant name, approval state — for humans and agents; never write
metadata expecting the model to render it). Order blocks by importance: identity, layout and
exact text first, because late fields are the first dropped when a model truncates.

## Specialist schemas

**B — Ideogram-native.** The documented contract; field names are the model's, not yours.
`style_description` takes `photo` **or** `art_style`, never both. Elements are `obj` or
`text`; important elements first, because long JSON loses its last elements. Disable Magic
Prompt for hand-authored JSON — it expands prose into JSON and can add unrequested props and
text. Non-conforming JSON is silently treated as plain text, so validate before sending.
Older Ideogram versions do not share this contract; see `references/model-dialects.md`.

```json
{
  "high_level_description": "The whole image in one or two narrative sentences — repeat make-or-break constraints here.",
  "style_description": {
    "aesthetics": "Rendering register in plain terms.",
    "lighting": "Key source, direction, quality.",
    "photo": "Lens, capture medium, grade — OR art_style for illustrated work, not both.",
    "medium": "photograph / illustration / render, as applicable.",
    "color_palette": ["#14424A", "#C75B39"]
  },
  "compositional_deconstruction": {
    "background": "The ground everything sits on, specifically described.",
    "elements": [
      {"type": "obj", "bbox": [120, 540, 880, 960], "desc": "Subject, moment, wardrobe, gaze — narrative, fully decided.", "color_palette": ["#C75B39"]},
      {"type": "text", "bbox": [60, 60, 180, 480], "text": "EXACT STRING", "desc": "Weight, case, alignment, colour role."}
    ]
  }
}
```

**C — Edit / character consistency.** The preserve/change separation is the point. Every
reference carries a role and a do-not-copy fence; a style reference contributes technique
only, an identity reference contributes that person only.

```json
{
  "references": [
    {"role": "identity", "source": "user-supplied portrait", "preserve": "face, hair, distinguishing mark", "do_not_copy": "pose, clothing, setting, lighting of the reference"},
    {"role": "style_technique", "source": "user-supplied sample", "preserve": "line weight, shading method, palette logic", "do_not_copy": "characters, faces, hair, clothing, poses, setting, objects, composition"}
  ],
  "character_anchors": "Locked wording: age, build, hair, mark, signature wardrobe pieces. Identical across the series, verbatim.",
  "edit": {"operation": "replace background / extend scene / restyle", "target": "what changes", "change_only": "the single variable this pass moves"},
  "preserve": ["identity", "pose and hand placement", "exact text and its placement", "palette roles"],
  "scene": "New environment, composition, camera and light — full blueprint density, not a delta.",
  "panels": [{"n": 1, "moment": "…", "camera": "…"}, {"n": 2, "moment": "…", "camera": "…"}],
  "output": "Deliverable form; ratio only if user-supplied.",
  "constraints": ["Exactly 2 panels.", "No new text.", "Hands keep their grip and finger count."]
}
```

A character sheet is this schema with `panels` as views (front, three-quarter, profile,
expression set, wardrobe set) and one shared `character_anchors` block; layout recipes live
in `references/character-workflow.md`. JSON keeps the anchors stable — the reference images
and identity lock are what actually hold the face.

**D — Product / style-lock.** Lock what must not drift; name the variables explicitly so a
variant changes one thing and the diff proves it.

```json
{
  "product": {
    "geometry": "Form, proportions, silhouette — what makes it this object and no other.",
    "materials": ["Brushed steel body, matte grip, glass window with a faint scratch."],
    "component_colours": [{"component": "body", "name": "signal red", "hex": "#B3231B"}, {"component": "grip", "name": "charcoal", "hex": "#2B2B2B"}],
    "label": "Exact label string, placement, typeface character, or 'no visible label'."
  },
  "style_lock": "Camera height and angle, lighting rig, grade, background treatment — fixed across the set.",
  "variables": {"environment": "the one thing this variant changes", "colourway": "…"},
  "composition": "Placement, frame share, deliberate copy space and where it sits, visual path to the product.",
  "preserve": ["product geometry", "component colours", "label string"],
  "exclusions": ["No hands unless specified — product rests on its surface with contact shadow."]
}
```

## Spatial, colour and count discipline

**Placement ladder** — climb only as far as the model honours:
1. Relational prose: "right of the doorway, below the hanging lamp, nearer than the counter."
2. Named zones and percentages: "right third, head at 20% from the top, feet at 92%."
3. Layout objects: rows, columns, panel arrays, alignment, a stated ground line.
4. Numeric bounding boxes — only on layout-trained models. Ideogram boxes are
   `[y_min, x_min, y_max, x_max]` on a 0–1000 grid, origin top-left: **y first**, the
   reverse of most graphics conventions. Transposed boxes are the classic silent failure.

Off the native models, state position redundantly: zone + relationship + scale + occlusion.
Any one cue may be dropped; four agreeing cues usually survive. Composition law is unchanged
(`references/composition.md`): off-center unless symmetry is the meaning, lead room, one
visual path, foreground obstruction to look past.

**Colour.** The portable unit is name + hex + role + coverage. Name and role survive on
models that ignore the code; the code steers where it is honoured. FLUX.2 documents hex
bound to a named object or component — bind it there, not in a global list. Ideogram takes
up to 16 global and 5 per-element palette colours and steers strongly, but does not lock
pixels. Recraft's exact colour is an API RGB parameter, not prompt JSON — use the parameter.
On GPT Image and Nano Banana a hex is a named target; photographic lighting will shift the
rendered pixels, so never promise exact compliance. Literal-rendering risk: codes and field
labels can be drawn as visible text. Keep hex inside the palette block, always paired with
name and role, and state in constraints that codes and labels must not render.

**Counts and relationships.** Arrays plus explicit totals: three subjects in the array and
"exactly three people" in constraints. Per subject: position, wardrobe, distinguishing
features — that binding is what stops attributes migrating between figures. Panels: a
`panels` array plus "exactly N panels". Text: one entry per string with its occurrence
count (`references/text-in-image.md`). Relationships get their own array of plain sentences
— "A holds B", "C occludes the lower-left foreground" — because a relationship buried in a
subject description is the first thing flattened. Attribute binding is the main claimed
benefit of structure; whether the syntax itself prevents bleed on level-3 models is
unverified, and labelled prose may do the same work. Write the bindings either way.

## Per-model serialization

| Model | Verdict |
|---|---|
| GPT Image family | Good as labelled structure; not proven superior to prose. Narrative values, exact text in quotes, explicit preserve/change rules. |
| Nano Banana / Gemini | Vendor guidance recommends narrative description and never mentions JSON. Practitioner value is real in edits, series and multi-reference roles — use structure there, prose elsewhere. |
| Seedream | Structured, layered prose. A flat schema cautiously; deep nesting is unsupported and gets flattened. |
| FLUX.2 | Vendor-documented JSON, hex bound per component. Do not rely on negative phrasing. The vendor rates prose equally good — choose by workflow, not superstition. |
| Midjourney | Avoid raw JSON in the prompt. Keep JSON as the internal brief; flatten to phrase chunks + parameters + references. |
| Ideogram 4.x | JSON-native; the best case for boxes, text placement and palette. Magic Prompt off for hand-authored JSON; important elements first; validate the schema. |
| Recraft | Structured design brief plus API colour controls. Raw JSON as prompt text is undocumented. |
| Hy Image | Long structured prose is the documented strength. JSON is unverified — serialize to layered prose. |
| Bria FIBO | JSON-native by training. The reference point for what a real contract looks like. |

Word floors, ceilings and dialect syntax still govern the serialized form
(`references/model-dialects.md`). Structure never licenses a thinner prompt.

## Hybrid workflow and conversion rules

**Format is the holder's decision; there is no default.** Prose, labelled prose and
JSON carry the same blueprint, and the person holding the skill chooses which one
they work in. Where they choose JSON, one workflow earns its keep: decide once in
the schema, serialize per target — Ideogram native JSON; FLUX.2 JSON or
ordered prose; GPT Image / Nano Banana JSON with narrative values or labelled sections;
Seedream, Hy Image and Recraft as layered structured prose preserving field order;
Midjourney as compressed phrases plus parameters. One set of decisions, many deliveries,
and a diff between variants shows exactly what changed.

**Narrative spine plus structured locks.** Open with the intent sentence — the moment in
plain narrative — then the blocks that lock identity, layout, palette and text. The spine
gives the model a scene to cohere around; the locks stop the details drifting. Pure schema
with no spine is where lifeless averaging creeps in.

**Reference extraction → JSON → subject swap.** Decode a style reference into a technique
block (line, shading, proportion, palette logic, texture, edge handling), then write an
entirely original subject, setting and composition into the remaining fields. The schema
makes the fence auditable: if a character, garment, prop or layout from the reference
appears in any field outside `style_technique`, the extraction failed. Identity and product
references follow schema C — role named, do-not-copy fence stated.

**Prose → JSON is an audit, not a transcription.** Extract every decision the prose makes
into its field. Mark missing decisions explicitly rather than inventing defaults silently —
an absent foreground or unstated gaze target is a finding. Resolve contradictions the prose
was hiding (two key lights, two palettes, a gaze both at and past the lens). Preserve exact
text strings, counts, colours, relationships and exclusions verbatim. Serialize for the
target model, then check the result field by field against the schema before delivering.

**JSON → prose preserves bindings, not labels.** Keep importance order, attribute binding
(which colour, garment and action belongs to which subject), spatial relationships and
constraints. Dropping the field names is fine; dropping the bindings is not. The prose must
pass the same Quality Gate (`references/quality-gate.md`) as any prompt written from scratch.

## Failure modes

- **Fields ignored or flattened.** Late and low fields drop first. Front-load identity,
  layout and exact text; repeat make-or-break constraints in the high-level description;
  keep a log of which fields a model ignores so the schema stops pretending.
- **Field collision.** Each block written in isolation, the whole describing two images:
  two lighting logics, a palette fighting the style block, a camera that contradicts the
  placement. Read the filled schema as one image before sending. One lighting logic, one
  palette logic, one camera, one style. Mood expressed through observables, never as a
  free-floating field that contradicts them.
- **Sparse template-filling.** "Centered", "natural", "cinematic", "beautiful" in every
  field: structure without decisions, the thin enemy in a costume. Every value must name
  something visible; if a value could fit any image, it decides nothing.
- **Over-constraint and lifeless averaging.** Every field locked, nothing left alive. State
  a hierarchy — what must hold, what may breathe — and give deliberate freedom where it
  helps ("background figures unposed, mid-gesture"). Keep the narrative scene-intent field.
  For atmospheric work, prose or hybrid beats a full schema.
- **Literal rendering of syntax.** Braces, field names, hex codes or labels drawn into the
  image, usually as signage or UI. Pair codes with names and roles, keep them in the
  palette block, state that codes and labels must not render; on level-3 models, labelled
  prose removes the risk entirely.
- **Negatives that summon the excluded thing.** A long exclusion list names everything you
  fear and the model renders the nouns. Keep exclusions short, pair each with its positive
  replacement state, and use native mechanisms (negative fields, parameters) where they exist.
- **Promises the model cannot keep.** Exact hex on a photographic model, exact counts of
  small repeated objects, pixel-precise placement off a native model. Specify the target
  honestly and judge the render against what the contract actually guarantees.
- **Invalid or mismatched schema.** Valid JSON only where it is required; no code fences
  around strict paste-in JSON; aspect, seed and size belong in app or API controls, not in
  invented fields the model has never seen. A field name you invented is a label, not a lever.
- **Debugging overhead.** Change one field at a time; fix the seed for comparisons where the
  platform allows it. After two failed patch rounds, rewrite from the brief — patched
  schemas accumulate contradictions exactly as patched prose does.

## Claims not to make

These circulate widely and are unverified. Do not encode them, repeat them to a user as
fact, or build a workflow that depends on them:

- "JSON is Nano Banana's / GPT Image's native language." It is level 3: labels read semantically.
- "Change one field and everything else stays identical." Nothing guarantees this off a
  native contract, and little guarantees it on one.
- "JSON prevents attribute bleed" as established fact. Binding helps; the syntax claim is unproven.
- Fake-precision fields — quality scores, numeric mood, creativity dials. Numbers without a
  documented contract are decoration.
- Deterministic language for pasted JSON: "locks", "forces", "guarantees" belong to level 1.
- Exact hex compliance on photographic models, where lighting owns the final pixel.

## Worked example

One shot, two serializations, identical decisions. A ferry deckhand coiling a wet mooring
line at first light; the eye lands on her hands and the rope, the harbour still asleep behind.

```json
{
  "intent": "First light on a working ferry deck; a deckhand coils a wet mooring line, harbour quiet behind her, eye lands on hands and rope.",
  "frame": "Medium-wide shot; subject head to knees fills the right third.",
  "subjects": [{
    "identity": "Woman in her late fifties, broad shoulders, grey hair in a tight braid, weather-reddened cheeks, a pale scar through the left eyebrow.",
    "moment": "Weight on her back foot, hauling the last loop of rope in with both hands, shoulders turned into the pull.",
    "face": "Brows lowered against the glare, eyes on the coil at her feet, mouth set, jaw tight with effort; gaze down-left at the rope, never at the lens.",
    "wardrobe": "Faded rust-orange oilskin jacket open over a dark wool sweater, sleeves pushed to the forearm, salt-stiffened cuffs."
  }],
  "environment": {
    "foreground": "Out-of-focus black steel bollard, lower-left corner, cropped by the frame edge, occluding the deck boards.",
    "midground": "Wet painted deck boards, puddles holding the sky; rope coil at her boots, contact shadow under both feet.",
    "background": "Moored fishing boats and two harbour cranes in thin mist, desaturated, softened by distance.",
    "props": ["Thick hemp mooring line, dark with seawater, frayed at the splice.", "Wooden crate stencilled PIER 9, lid ajar, behind her left boot."]
  },
  "composition": "Subject right third with lead room to the left where the rope runs out of frame; horizon high, clear of her head; visual path from bollard along the rope to her hands.",
  "camera": "Lens at waist height, slight upward tilt, three-quarter front angle, 35mm perspective, focus on hands and face, foreground bollard soft.",
  "lighting": "Low sun breaking over the harbour wall from frame left, warm and raking; cool blue-grey fill from the mist; rim of warm light on braid and shoulder; long soft shadows across wet boards.",
  "palette": [
    {"name": "deep harbour teal", "hex": "#14424A", "role": "dominant ground: water, deck shadow, mist base", "coverage": "most of frame"},
    {"name": "rust orange", "hex": "#C75B39", "role": "subject accent: oilskin jacket", "coverage": "small, focal"},
    {"name": "wet slate", "hex": "#4A5560", "role": "secondary: deck boards, bollard, crates", "coverage": "lower frame"},
    {"name": "pale dawn amber", "hex": "#E8B36A", "role": "light accent: sun edge, puddle reflections", "coverage": "thin highlights"}
  ],
  "style": "Photograph, full-frame digital capture, natural colour, fine grain in the shadows, no retouching sheen; visible pores, salt crystals on the rope fibres.",
  "mood": "Quiet exertion carried by raking warm light against cold mist, lowered brows, weight committed to the pull.",
  "text_elements": [{"string": "PIER 9", "hierarchy": "minor, environmental", "placement": "stencilled on the crate lid behind her left boot", "typography": "worn white stencil capitals", "colour": "weathered white", "count": 1}],
  "relationships": ["Both hands grip the rope; the rope runs from her hands out of frame left.", "The bollard occludes the lower-left foreground.", "The crate sits behind and below her left boot, clear of the coil."],
  "constraints": ["Exactly one person.", "The text PIER 9 appears once; palette codes and field labels must not render.", "No plastic skin — pores, redness at the nose and cheeks, wind-chapped lips."]
}
```

The same decisions as labelled prose — the form to send a level-3 model when machine
handling buys nothing:

```
Intent: first light on a working ferry deck, a deckhand coiling a wet mooring line, the
harbour quiet behind her, eye landing on her hands and the rope. Subject: a woman in her
late fifties, broad shoulders, grey hair in a tight braid, weather-reddened cheeks, a pale
scar through the left eyebrow; weight on her back foot, hauling the last loop of rope in
with both hands, shoulders turned into the pull; brows lowered against the glare, eyes on
the coil at her feet, mouth set, gaze down-left at the rope, never at the lens; faded
rust-orange oilskin jacket open over a dark wool sweater, sleeves pushed to the forearm,
salt-stiffened cuffs. Camera and composition: medium-wide, head to knees filling the right
third, lens at waist height with a slight upward tilt, three-quarter front, 35mm
perspective, focus on hands and face; lead room to the left where the rope runs out of
frame, horizon high and clear of her head. Depth: out-of-focus black steel bollard cropped
by the lower-left corner, occluding the deck boards; wet painted boards and puddles holding
the sky at her boots, rope coil dark with seawater and frayed at the splice, contact shadow
under both feet; moored fishing boats and two harbour cranes in thin mist behind, desaturated
and softened by distance. Light: low sun breaking over the harbour wall from frame left,
warm and raking, cool blue-grey fill from the mist, warm rim on braid and shoulder, long soft
shadows across the wet boards. Palette: deep harbour teal dominant in water, deck shadow and
mist; rust orange focal on the jacket; wet slate in boards, bollard and crates; pale dawn
amber only as sun edge and puddle reflections. Surface: photograph, full-frame digital
capture, natural colour, fine grain in the shadows, visible pores, salt crystals on the rope
fibres, wind-chapped lips. Text: PIER 9 stencilled once in worn white capitals on the crate
lid behind her left boot. Constraints: exactly one person; no plastic skin.
```

Neither version decides more than the other. The JSON earns its keep when the shot becomes a
series — swap the environment block, keep the identity and palette locked, diff the change.
The prose earns its keep when it is one image, sent once, to a model that reads labels and
sentences the same way. The holder chooses the format; the job only informs the
recommendation. Then fill every field like it matters — because wherever the prompt
is silent, in braces or out of them, the model renders the average.
