# Character Sheets and Consistency System

A character sheet is not a poster of a person. It is a production instrument: a set of
controlled views that lets every later generation — scene still, keyframe, image-to-video clip
— answer "who is this, exactly?" without re-inventing the answer. Build the system once, then
spend generation effort on shots, not on re-casting the lead in every frame.

Two laws govern everything below.

**Style reference means style only.** A style reference contributes rendering technique —
linework, shading, texture, medium, proportions, palette — and nothing else. Never carry its
characters, faces, hair, clothing, poses, settings, objects, or composition into new work;
every new prompt gets original subjects in original environments (see `style-dna.md`). An
identity reference is a different instrument, used only when the user supplies their own
character or product to preserve. Its role is named explicitly every time, with a do-not-copy
fence stating what must not transfer (background, pose, lighting, wardrobe, other people).
Confusing the two roles is the single most common cause of accidental clones and of style
bleed.

**Legibility first.** Every sheet and every frame must read in one glance: who this is, what
state they are in, what the panel is for. Novelty never overrides that read. Complexity here
means decision density and correct bindings inside the model's effective budget — not maximum
word count. Panel counts and prompt ceilings are limits, not targets; a sheet with four panels
that each answer a real question beats nine panels padded to look complete.

## When to use which sheet

Choose the smallest sheet that answers the questions the production will actually ask.
Escalate only when a downstream failure proves a view missing.

- **One-off image, no recurrence:** no sheet. Write one strong prompt with a concrete identity
  description and move on.
- **Recurring character, few scenes, one outfit:** master identity anchor plus the minimum
  viable set — three-quarter view, profile, front face close-up, full body. This covers most
  short-form work.
- **Recurring character across many scenes or angles:** identity lock sheet (turnaround) plus
  face close-up. Add expression and wardrobe sheets only for states the script actually uses.
- **Dialogue, close-ups, emotional beats:** add an expression sheet, built from the approved
  hero, script-led.
- **Costume-driven work, outfit changes, damage or disguise arcs:** add a wardrobe sheet per
  outfit state. Wardrobe is versioned state, not a paragraph that mutates.
- **Signature object, weapon, tool, vehicle interior, insignia:** prop/detail sheet, separate
  from the body. Turnarounds stay clean-handed.
- **Series, short film, anything with a look that must hold across locations:** a style/look
  sheet, kept separate from every character sheet. Look and identity are different locks;
  merging them contaminates both.
- **Full production package (handover, team, long project):** the 9-section template below as
  a completeness checklist — not as a target for one generated image.

If a panel cannot name the downstream question it answers, it does not earn its place (see the
functional-panel test at the end).

## The production pipeline

Consistency is a pipeline, not a prompt trick. Each stage locks one thing and hands a clean
artifact to the next.

1. **Written character card / bible (text first).** Age, face geometry, skin, eyes, brows,
   nose, mouth, marks, hair system, build, posture, silhouette, base wardrobe, palette with
   roles, and two or three unrepeatable details no generic output lands on by accident (a scar
   through one brow, a chipped tooth, a faded inner-wrist tattoo). No vague words: "attractive
   25-year-old" is not a card; "26, oblong face, wide-set hazel eyes, faint acne scarring on
   the left cheek, chipped front tooth" is. For stylized characters, record the proportion
   system and eye construction from the style DNA so the character stays on-model. Exact
   values — hex codes, measurements, fabric names — live here, in text, where they stay exact.
2. **Master identity anchor.** One neutral front portrait, generated or supplied, approved by
   eye against the card. This is the single source of identity. Every later frame derives from
   this image, never from another derived frame.
3. **Turnaround set.** Front, three-quarter, profile, back, plus a face close-up, all
   generated from the master anchor. Hair and silhouette are identity locks; the back view
   exists so later generations do not invent hair length, hoods, or back-of-head shape.
4. **State sheets as the script demands.** Expression, wardrobe, prop, and detail references,
   each separate, each only for states that occur. Per-beat or per-state sheets beat one
   master sheet when appearance changes across the story.
5. **Style/look sheet.** Palette, light logic, lens, texture, grade, world rules — separate
   from character material (below).
6. **Approved scene keyframes.** Scene stills built from the plates above, approved before any
   motion work. The approved still is the real consistency lock; it becomes the first frame.
7. **Image-to-video.** Motion-only prompt over the approved still; first- plus-last-frame mode
   where clips must connect. Quality control and repair happen on stills, in short clips —
   never by regenerating a long clip and hoping identity survives.

**Never chain panel to panel.** Generating view B from view A, then view C from view B,
compounds small errors until the result is a cousin of the character, not the character. Every
view and every frame generates from the master portrait (or from an approved still that itself
came from the master). One hop from the anchor, always.

**One image versus separate plates.** A multi-panel single image suits human review and suits
some models' layout adherence, but downstream tools work better from individual cropped
panels: a composite shrinks each face, and small faces carry weak identity. Generate the sheet
for review if useful, then crop panels into separate plate files for actual reference use.
Keep a library of 5–8 plates per character; send only 2–4 per generation — the ones relevant
to that shot's angle and state. More references is not more consistency; irrelevant references
are noise the model must average away.

## Sheet conventions (all types)

These conventions exist because dramatic presentation hides identity and then bakes itself
into every downstream frame.

- **Background:** plain white, off-white, or mid-grey seamless. No environment, no props, no
  set dressing.
- **Light:** soft, even, diffused, frontal. Neutral grade. No rim drama, no chiaroscuro, no
  coloured gels — shadow is where identity information goes to die, and a baked-in lighting
  scheme will fight every scene's own light.
- **Camera:** eye-level, low-distortion (longer focal length feel), same distance logic across
  views. No wide-angle stretch, no heroic low angle.
- **Pose:** neutral standing, feet flat and visible, arms slightly away from the body, hands
  visible and relaxed — a relaxed A-pose. Same stance, same scale, same alignment, same ground
  line across every view in the set. A turnaround whose views drift in height or stance
  teaches the model that the character's proportions are negotiable.
- **Hands clean:** no held props in turnaround views. Props get their own reference (front,
  side, state, grip) so grip and scale are decided once, deliberately.
- **Palette swatches** carry roles and material ("coat: deep oxblood wool", "skin undertone:
  warm olive"), not bare colour chips. Text and hex labels inside generated sheets frequently
  render as gibberish; keep exact values in the written bible and put no labels in the image
  unless the model in use handles text reliably. Fake labels and fake UI are banned filler.
- **Aspect follows panel geometry.** Wide strip for a turnaround row, portrait for face and
  expression work, tall for full-body, square for details. Frame shape is a composition
  decision: state it as a parameter or brief, and compose the sheet to survive that shape
  rather than cropping a square into a strip after the fact.

## Prompt architecture for any sheet

Order matters; models weight early, concrete structure. Build every sheet prompt in this
sequence:

1. **Deliverable and layout** — what the image is, exact panel count, exact arrangement
   ("five-panel horizontal turnaround strip, equal panel widths, shared ground line").
2. **Identity source** — the reference role, named: "Image 1 is the identity reference;
   preserve this exact face, hair, and build." Image 1 is identity, always; never let role
   order drift between generations.
3. **Invariant identity block** — verbatim, same word order every time (discipline below).
4. **Wardrobe invariant** — the outfit state for this sheet, fixed.
5. **Panel-by-panel views** — each panel's angle, framing, and what it must show, in layout
   order.
6. **Continuity rules** — same person, same scale, same stance, same light, same background
   across panels.
7. **Side and back specifics** — what the profile and back must prove: nose and brow line,
   hair mass and length from behind, garment back construction, anything asymmetric and which
   side it lives on.
8. **Style lock** — rendering technique only, from the style DNA.
9. **Exclusions** — targeted negatives by group (below).

**Negatives, targeted by group.** Positives first; exclusions name the failure, not a generic
quality wish. Maintain groups and update the block whenever a flaw recurs: identity drift
(different face, changed age, marks missing), wardrobe drift (changed garment, added logo,
wrong fastening), anatomy (extra fingers, fused hands, distorted feet), layout (merged panels,
uneven scale, cropped feet), contamination (background objects, other people, text,
watermark), style bleed (photoreal skin in a painted sheet, or the reverse). Use a model's
native negative mechanism only where one genuinely exists (for example Midjourney's `--no`);
elsewhere fold exclusions into plain declarative sentences. Check `model-dialects.md` for what
the current model actually supports — reference and negative mechanics are version-locked and
change without asking.

## Sheet types: layouts and skeletons

Skeletons use bracketed slots. Fill slots from the bible; keep the structure and the identity
block untouched between regenerations.

### Identity lock sheet (turnaround)

Layouts, smallest first: **4-panel minimal** (face close-up, front, side, back); **5-view
row** (front, three-quarter, profile, three-quarter back, back); **6-panel** (5-view row plus
mid-shot); **7-view two-row** (full-body row over a face row: front, three-quarter, profile,
back above; face front, face three-quarter, face profile below). Front/back plus detail insets
is the costume-heavy variant. Wide aspect for rows; two-row goes nearer square.

```text
[Deliverable] Five-panel horizontal character turnaround strip, equal
panel widths, one shared ground line, plain off-white seamless background.
[Identity source] Image 1 is the identity reference — preserve this exact
face, hair, build, and marks in every panel. Do not copy its background,
lighting, or pose.
[Identity block] <verbatim identity block>
[Wardrobe] <base outfit state, fixed across panels>
[Panels] 1: full-body front, neutral standing, feet flat and visible,
arms slightly away from body, hands visible and empty. 2: full-body
three-quarter. 3: full-body left profile. 4: full-body three-quarter back.
5: full-body back, hair length and garment back construction clearly shown.
[Continuity] Same person, same height and scale, same stance, same soft
even frontal light, eye-level camera in all five panels.
[Style lock] <rendering technique only>
[Exclusions] No other people, no props, no text, no labels, no dramatic
lighting, no cropped feet, no merged panels.
```

### Expression sheet

A separate 3×3 grid (or 2×3 / 2×4 for fewer states) of head-and-shoulders panels: **6–8
script-led states**, chosen from beats the character actually plays — not a generic emotion
catalogue. Identical framing, identical light, identical wardrobe and hair; vary only the
facial muscles. An expression that never occurs in the script is filler, and filler panels
teach drift. Build from the hero portrait, one variable changed per panel.

```text
[Deliverable] 3x3 expression grid, nine equal head-and-shoulders panels,
plain grey seamless background, identical framing in every panel.
[Identity source] Image 1 is the identity reference — same exact face,
hair, and marks in all nine panels.
[Identity block] <verbatim identity block>
[Panels, row order] neutral rest; listening, slight brow lift; suppressed
anger, jaw set, lips pressed; grief held back, eyes wet, mouth still;
dry amusement, one brow raised; fear, eyes wide, breath caught; resolve,
chin level, gaze direct; exhaustion, lids heavy; quiet relief, shoulders
dropped. Only facial muscles change between panels.
[Continuity] Same head size, same camera distance, same soft frontal
light, same wardrobe in every panel.
[Exclusions] No head tilts for drama, no changed hairstyle, no text, no
labels, no different people.
```

### Wardrobe sheet

One sheet per outfit state. Layout: front, side, back on the body, or flat lay when
construction matters more than fit; detail insets for collar, cuff, hem, fastenings, footwear,
and which side an accessory lives on. Record fabric, weight, wear, and damage state in the
bible; show them in the panels. Solid colours and simple shapes survive regeneration; logos,
stripes, and busy prints are drift magnets — if the design needs them, expect to repair them
often, or simplify the design.

```text
[Deliverable] Three-panel wardrobe sheet, front / side / back full-body,
plus two detail insets: collar and cuff construction, footwear.
[Identity source] Image 1 is the identity reference — same exact person;
this sheet changes clothing only.
[Wardrobe state] <outfit name and version>: <garments, fabric, colour
roles, fit, wear/damage state, fastenings, accessory side>
[Panels] 1: front, arms slightly away from body so silhouette and
fastenings read. 2: left side, hem and cuff line visible. 3: back, seams
and closures visible. Insets: collar/cuff detail; shoes, front three-quarter.
[Continuity] Same person, scale, stance, light, and background as the
identity sheet.
[Exclusions] No added logos or prints, no changed garment colours, no
fashion poses hiding construction, no props in hands.
```

### Prop / detail sheet

For signature objects and identity details too small to survive in a full-body panel: tattoos,
scars, jewellery, insignia, a tool, a weapon, a bag. Layout: front, side, and state views
(open/closed, worn/held, clean/ damaged) plus a grip panel showing hand scale and hold. Square
aspect suits most detail work. The grip panel is what stops every scene from inventing a new
way to hold the thing.

```text
[Deliverable] Four-panel prop sheet on plain off-white seamless: front,
side, open state, grip.
[Reference role] Image 1 is the prop reference — preserve this exact
object, materials, and proportions. Image 2 is the identity reference for
the hand in the grip panel only.
[Object] <object, materials, colour roles, wear, distinguishing marks>
[Panels] 1: front, centred, full object visible. 2: left side profile.
3: open/in-use state. 4: held in one hand, grip and scale clear.
[Exclusions] No extra objects, no text or logos beyond those specified,
no background environment, no second person.
```

### Full production sheet

The 9-section template is a completeness checklist for a production package, assembled from
separate plates — not a brief for one generated mega-image. Sections: (1) identity anchor
portrait, (2) turnaround row, (3) face close-ups front/three-quarter/profile, (4) expression
grid, (5) wardrobe states, (6) prop and detail plates, (7) palette with roles and materials,
(8) silhouette and proportion notes, (9) do-not-change list (marks, asymmetries, accessory
sides, hair system). If a composite is needed for review, build it from approved plates;
generate plates individually so faces stay large enough to carry identity. A front/back layout
with detail insets plus a separate 3×3 expression grid is the practical mid-size package for
most productions.

```text
[Package assembly — plates generated separately, composited only for review]
1 anchor portrait · 2 turnaround row · 3 face close-ups · 4 expression grid ·
5 wardrobe state sheets · 6 prop/detail plates · 7 palette with roles/materials ·
8 silhouette and proportion notes · 9 do-not-change list.
[Rule] Every plate derives from the anchor (section 1), never from another plate.
```

### Style / look sheet (separate from character)

The look bible holds: palette of 5–7 colours with roles, light logic (source, direction,
hardness, what shadows do), lens and camera character, texture and grain, format, grade, world
rules (what exists, what never appears), composition rules, and a never-list. The deliverable
is operational, not decorative: a fixed style string, a fixed negative block, 3–5 anchor
stills that embody the look, and version control so a look change is a decision, not an
accident. Test a look with six stills before committing: wide shot, close-up, prop insert,
night scene, brightest scene, darkest scene. If the style string holds identity-neutral across
all six, it is a look; if it only works on the hero shot, it is a mood. Style references lock
look, never identity, and they can bleed subject matter — fence them like any reference (see
`reference-workflow.md`).

```text
[Deliverable] Style anchor still, no recurring character: <neutral scene
that exercises the look>.
[Style string] <fixed rendering, palette roles, light logic, lens,
texture, grade — verbatim every time>
[World rules] <what belongs in this world; what never appears>
[Fixed negative] <style-bleed and contamination exclusions, verbatim>
```

## Identity block discipline

The identity block is the text carrier of identity: a compact, concrete description compressed
from the bible — age, face geometry, eyes, brows, skin and its marks, hair system, build,
unrepeatable details. Write it once. Reuse it **verbatim, same word order, every prompt**.
Synonyms drift: "auburn hair" one day and "reddish-brown hair" the next are two different
casting decisions to a model. Editing the block is a recast; do it deliberately, re-approve
the anchor, and version the bible.

Keep four blocks separate and in this order: **identity** (who), **wardrobe state** (what they
wear in this state), **style** (how it renders), **shot** (what this frame does). Identity
first, always. Merging wardrobe into identity makes outfit changes corrupt the face; merging
style into identity makes a look change recast the person. Generic beauty vocabulary —
beautiful, stunning, flawless, perfect skin — breaks consistency: it pulls every generation
toward the model's average attractive face and erases the marks that make this face this face.
Specificity is the lock; praise is solvent.

**Consistency carriers, ranked.** Know what is actually holding identity in any given setup,
strongest first:

1. **Trained identity** (a LoRA, a Soul ID, or equivalent) — identity in the weights;
   strongest, costs setup.
2. **Reference images / elements sent every generation**, roles labelled — the workhorse.
   Front anchor plus the angle-relevant plate.
3. **Approved still as first frame** — for video, the strongest practical lock; motion
   inherits identity instead of re-rolling it.
4. **Verbatim identity text block** — necessary, insufficient alone. Text describes a type;
   references specify a person.
5. **Style references and moodboards** — lock look, not identity, and can bleed subjects into
   frames if unfenced.
6. **Seeds** — weakest. A seed is not a character; it is a noise starting point that happens
   to repeat under identical conditions. Change the prompt and the "same seed, same person"
   promise evaporates.

Folklore to exclude from briefs and from advice: seed-equals-character, magic consistency
phrases, percentage consistency claims, exact word or image counts presented as thresholds,
and "more references equals more consistency." None of these survive contact with a real
production.

## Wardrobe and state versioning

Treat appearance as versioned state. Each outfit, injury, disguise, age stage, or damage level
is a named state with its own sheet and its own wardrobe block; the identity block underneath
never changes. A scene prompt names the state ("wardrobe state: rain-soaked, coat torn at left
cuff") rather than re-describing garments from memory. Change state by **masked edit** on an
approved still where possible, not by regeneration — regeneration re-rolls the face to change
a coat. The same rule governs expression: derive from the hero with single-variable changes,
and approve each state plate before it enters the library. When a state is retired, retire its
plates; sending a superseded wardrobe reference "for extra consistency" is how last act's
costume walks into this act's scene.

## Multi-character scenes

Groups fail in four predictable ways: **face averaging** (two faces converge toward a blend),
**trait migration** (one character's mark, hair, or accessory appears on another), **wardrobe
swaps**, and **scale normalisation** (height differences quietly erased). Countermeasures, in
order:

- Lock each character solo first. A character who is not stable alone will not stabilise in a
  crowd.
- Design contrast into the cast: distinct silhouettes, distinct signature colours, distinct
  hair masses. Two similar leads in similar coats is a self-inflicted averaging problem.
- Fix screen positions and keep them ("Character A frame-left, Character B frame-right")
  across coverage; bind each identity block to its position and wardrobe colour in the prompt.
- Early coverage separated and non-touching: overlapping bodies and touching faces are where
  migration happens. Earn contact shots after separated coverage holds.
- Approve a group master still — the cast together, neutral scene — and derive group scenes
  from it.
- Budget retry volume honestly. Multi-character identity is a selection problem as much as a
  prompting problem; generate candidates and pick, rather than polishing one prompt forever.

## Downstream handoff: scenes and image-to-video

A scene prompt is assembled, not improvised: identity block verbatim, wardrobe-state block,
style string, then the shot's own decisions — moment, camera, placement, depth, light, palette
— at full decision density. The identity block counts toward the model's budget but does not
substitute for shot decisions; a prompt that is all identity and no shot produces a well-cast
nothing. Send 2–4 plates matched to the shot: front anchor always, plus the plate nearest the
shot's angle, plus wardrobe or prop plate if that state is in frame. Label every reference's
role and exclusions every time, even when it feels repetitive — the model has no memory of
last generation's labels (see `reference-workflow.md`).

Approve the scene still before motion. For image-to-video, the prompt describes **motion
only** — what moves, how the camera moves, what stays still — because identity, wardrobe, and
look are already in the frame. Re-describing the character in a motion prompt invites the
video model to re-cast them mid-clip. Where clips connect, use first-plus-last-frame mode so
the join is designed, not discovered. Keep clips short, QC on stills and first/last frames,
and repair by returning to the still stage: a broken identity in motion is fixed with a better
keyframe, not a longer motion prompt.

## JSON for sheets

Structured prompts earn their keep exactly here: layouts with exact counts and an identity
that must repeat without paraphrase. Declare the panel count three ways — in the shots array,
as a total, and as a constraint — so a dropped or merged panel is a visible violation, not a
silent drift. Keep `text_labels` false unless the model renders text reliably. Full mode,
schema discipline, and when JSON hurts more than it helps: see `references/json-prompting.md`.

```json
{
  "task": "character turnaround sheet",
  "reference_roles": {
    "image_1": "identity — preserve exact face, hair, build, marks; do not copy background, lighting, or pose"
  },
  "layout": { "type": "horizontal strip", "panels": 5, "shared_ground_line": true },
  "identity_block": "<verbatim identity block>",
  "wardrobe_state": "<named state, fixed across panels>",
  "shots": [
    { "id": "front", "view": "full-body front, neutral standing, feet visible, hands empty" },
    { "id": "three_quarter", "view": "full-body three-quarter" },
    { "id": "profile", "view": "full-body left profile" },
    { "id": "three_quarter_back", "view": "full-body three-quarter back" },
    { "id": "back", "view": "full-body back, hair length and garment back shown" }
  ],
  "alignment_rules": ["same scale", "same stance", "same soft frontal light", "plain off-white seamless"],
  "constraints": ["exactly 5 panels", "same person in every panel", "no props", "no other people"],
  "text_labels": false
}
```

## Model notes

Practitioner consensus repeatedly chooses the Nano Banana family for multi-panel sheet work,
on layout adherence — panels stay separate, counts hold, identity carries across a grid. That
is consensus, not an independent benchmark; treat it as a starting hypothesis and verify on
the character in hand with one test sheet before committing a production. Midjourney's
reference mechanics are version-locked: character reference exists only in older versions,
omni-reference in one version, and the current editing model accepts only limited references —
check `model-dialects.md` for the syntax that matches the version actually in use, and never
assume a flag from memory still exists. In every model, a style reference is style only and
never an identity carrier, whatever the flag is called.

## Failure modes and fixes

- **The cousin problem** — face almost right, subtly someone else. Cause: chained derivation
  or text-only identity. Fix: regenerate from the master anchor; add the angle-matched plate;
  check the identity block is verbatim.
- **Marks vanish** — scars, moles, freckles smoothed away. Cause: beauty vocabulary, small
  face in frame, over-strong style reference. Fix: remove praise words, send the face close-up
  plate, name the mark's exact side and position in the block.
- **Hair reinvention** — length, parting, or back-of-head changes. Cause: no back or profile
  plate in the send set. Fix: include them; specify the hair system (cut, length, texture,
  hairline) in the block, not just colour.
- **Wardrobe drift** — garment mutates, logo appears, accessory switches sides. Cause:
  wardrobe described from memory, busy print design, stale state plate. Fix: name the state,
  send the wardrobe plate, simplify the design, retire superseded plates.
- **Panel merging / count drift** — layout collapses. Cause: too many panels for the model,
  vague layout language. Fix: fewer panels, exact count declared in layout and constraints,
  JSON structure, or generate plates individually and composite for review.
- **Baked-in drama** — scene frames inherit sheet lighting or pose. Cause: dramatic sheet
  presentation, unfenced identity reference. Fix: neutral sheet conventions; fence the
  reference ("identity only; do not copy lighting, pose, background").
- **Style bleed** — rendering technique or subject matter leaks from a style reference. Cause:
  style and identity roles merged. Fix: separate sheets, separate blocks, explicit do-not-copy
  fence; re-check against `style-dna.md`.
- **Group averaging** — cast converges. Fix per multi-character section: solo locks, designed
  contrast, fixed positions, separated coverage, group master, selection volume.

When a flaw recurs twice, promote its fix into the standing negative block and the bible's do-
not-change list. A production system learns in writing or it relearns by regeneration.

## The functional-panel test

Before generating any sheet, interrogate every panel: **what downstream question does this
panel answer that no other panel answers?** "What does the back of the hair look like" earns a
panel. "It looks impressive" does not. Ban filler outright: hero action poses, beauty
portraits, scene vignettes, near-duplicate three-quarter views, unscripted expressions,
environment panels, props in every view, fashion poses that hide garment construction, fake
labels and fake UI. Poses on a sheet are functional for production — neutral, comparable,
measurable — never decorative. If removing a panel changes no downstream decision, remove it
and give its pixels to the faces that remain. Then run the finished sheet through `quality-
gate.md`: legibility in one glance, identity intact in every panel, layout exact, nothing
present that the production did not ask for.
