# Style DNA — Copy the Technique, Never the Content

## Contents
1. The style-only law
2. Decode protocol
3. Technique variables — the twelve axes
4. Style string construction
5. Style bible and the six-still test
6. Bleed check (decontamination)
7. Anti-default specification
8. Series locking
9. Decoded style library

---

## 1. The style-only law

**Style is how it is made. Content is what is shown. Take all of the first, none of the second.** This is
the core law of this file. It applies to reference images, named artists, named shows, studios, games,
films, photographers, and any "make it look like X" request, without exception and without a favourite:
no style is pre-decoded, privileged, or exempt. Every style is decoded by the same protocol in §2,
whether it arrives as an image, a name, or a moodboard.

Extract rendering technique only: medium, linework, shading model, texture, proportions as a system,
palette logic, light logic, finish. Never carry over characters, faces, hair, clothing, poses, gestures,
expressions, settings, architecture, props, creatures, vehicles, logos, symbols, signature motifs, story,
or composition. Every new prompt gets an entirely original subject in an entirely original environment,
composed fresh.

| STYLE — extract and use | CONTENT — never carry over |
|---|---|
| Medium and surface (cel on clean canvas, watercolor on cold-press paper) | Who the subject is |
| Line behaviour (weight, taper, colour, closure) | Faces, face shapes, hairstyles, hair-colour combinations |
| Shading structure (cel bands, gradients, hatching) | Costumes, outfit silhouettes, uniforms, accessories |
| Edge handling (hard, soft, lost-and-found) | Props, weapons, vehicles, creatures, mascots |
| Palette logic (how colour is used, shadow hue shift) | A character's or scene's signature colour scheme |
| Light rendering (rim as a clean band, shaped speculars) | Settings, locations, architecture, landmarks |
| Proportion system (head-to-body ratio, eye construction as a system) | Background objects and set dressing |
| Texture and surface marks (paper tooth, brush drag, halftone) | Pose, gesture, expression of the reference |
| Background treatment (painted, unlined, simplified) | Composition, layout, framing, camera angle |
| Detail distribution (where detail clusters, where it simplifies) | Logos, emblems, text, titles, signature motifs |
| Effects grammar (speed lines, halation, grain behaviour) | The story or scene of the reference |
| Rendering finish (flat, airbrushed, painterly, printed) | Character colour-coding of any specific figure |

Two boundary cases, decided the same way every time:

- **Palette sits on both sides.** Palette *logic* (muted earth tones with one saturated accent, shadows
  shifting toward violet) is style. A specific character's or scene's signature colour combination is
  content.
- **Composition is content.** The reference's layout, pose, and camera angle are never reused under a
  style reference. Composition may only be borrowed under an explicit composition reference, fenced as in
  `reference-workflow.md`, and even then only its spatial structure — never its subject matter.

**Named styles without a reference.** When the user says "like [artist / show / studio / game]": the name
never appears in the prompt; decode it into the axes from what you reliably know; never use that work's
characters, costumes, creatures, settings, or signature motifs. If your knowledge is thin, state what you
are assuming in one line and invite a reference image. Never invent a style's traits and present them as
decoded.

**Photographic styles decode the same way.** Documentary and photographic looks are technique variables,
not subject matter: capture system (format, lens behaviour, focus falloff), grain, halation and focus
behaviour, available-light logic, exposure flaws (blown highlights, flash falloff, motion blur), and
observational framing habits. *Photorealistic* means plain photographic capture. A near-photoreal CG /
game-engine cutscene look is a different decoded style; when that is intended, name it as such in the
style string, and never substitute one for the other silently.

## 2. Decode protocol

The general mechanism that decodes **any** reference. Run it in order; do not skip the separation step,
which is where leakage is prevented rather than caught.

1. **Observe.** Read the actual image — never work from a description alone; descriptions drop the
   decisions that matter (exact palette behaviour, line weight, light quality, finish). For a named
   style, recall it or ask for a reference.
2. **Name the technique variables.** Fill the axes in §3 with checkable facts: "one hard cel shadow tone,
   shadows shifted cool" is checkable; "pretty anime style" is not.
3. **Separate technique from subject matter, explicitly, in two lists.** *Borrow:* the technique fields.
   *Never borrow:* every subject noun you can see — who, wearing what, holding what, standing where,
   posed how, framed how. Writing the never-borrow list is mandatory; an unwritten fence does not hold.
4. **Write the style string** (§4) from the borrow list only. If a subject noun from the reference
   appears in the style string, the decode has already failed — remove it and replace it with the
   technique variable it was standing in for.
5. **Subject swap.** Keep the treatment fields fixed; replace subject and identity entirely — new face
   shape, hair cut and colour, wardrobe silhouette, setting, moment, composition. This swap is the proof
   of decoding: technique that only works on the original subject was never extracted.
6. **Test on an unrelated subject** and run the bleed check (§6). For a style that will be reused, run
   the full six-still test (§5).

Declare the split in one line before the prompt when delivering: "Taken: [technique fields]. Invented:
subject, character, setting, composition."

## 3. Technique variables — the twelve axes

Write at least six of these for any stylized prompt; put the strongest two to four in the style lead (the
opening of the prompt). Legibility first: a style string is decision density within the model's budget,
not a catalogue — every axis named must change pixels, and axes that fight each other get resolved, not
stacked.

1. **Medium and surface** — what it is made with and on.
2. **Line** — present or absent · weight (hairline, medium, heavy) · variation (uniform vs pressure-
   tapered) · colour (black, sepia, coloured line matching local hue) · closed or broken contours · outer
   contour heavier than interior lines.
3. **Shading model** — flat (none) · one hard cel shadow tone · two-tone with core shadow · soft gradient
   · airbrushed · hatching · cross-hatching · stippling · screentone · fully rendered painting.
4. **Shadow colour** — shifted toward violet, blue, red-brown · multiplied local colour · neutral grey.
5. **Edges** — hard everywhere · soft everywhere · lost-and-found (hard at the focal point, dissolving at
   the periphery).
6. **Palette with roles** — limited set · local-colour dominant · pastel high-key · saturated primaries ·
   muted earth with one accent · complementary pair. Name each colour's job (dominant field, accent,
   shadow family), not just its hue.
7. **Light logic** — where light comes from and how it is drawn: rim as a thin clean band · speculars as
   hard graphic shapes · bloom/halation around highlights · ambient occlusion in contact areas ·
   available light only · no lighting (flat local colour).
8. **Proportion system** — head-to-body ratio (≈8 heads fashion, ≈7.5 naturalistic, ≈6 youthful, ≈5
   stylized, ≈2–3 compact) · eye size and construction as a system · nose rendering (single line, small
   shadow wedge, full form) · mouth and hand simplification.
9. **Texture and grain** — paper grain · canvas weave · bristle drag · dry-brush · wet bleeds and
   granulation · halftone dots · print misregistration · film grain · digital clean.
10. **Background treatment** — lined like the figures · painted with no line · simplified colour blocks ·
    soft wash · highly rendered.
11. **Detail distribution** — where detail concentrates (faces, hands, the focal object) and where it
    drops away (simplified folds, background shapes). This axis does more for legibility than any other:
    one detailed zone, quiet everywhere else.
12. **Effects grammar and finish** — speed lines · impact flashes · screentone gradients · motion smears
    · halation · final finish (flat, glossy, matte, printed, projected). Only if the style actually uses
    them.

For photographic styles the same axes translate: medium = capture system and format; line = edge acuity
and focus behaviour; shading = exposure and contrast curve; texture = grain/halation; light logic =
available vs shaped light; proportion = lens compression; finish = grade. Decode, don't vibe.

## 4. Style string construction

The style string is the portable output of a decode: one to three sentences, technique nouns only,
reusable verbatim across subjects.

- **Lead with medium + line + shading** — the three fields models weight most. Then palette logic, light
  logic, texture, finish, in that order.
- **No subject nouns, no proper names, no scene words.** "Glossy strand-by- strand hair with sharp
  specular streaks" is technique; naming whose hair, or the setting it was seen in, is leakage.
- **Pair every positive with its exclusion** where a default threatens (§7): "flat local colour, no cast
  shadows" survives; "flat colour" alone drifts.
- **Palette:** 5–7 colours with roles. Hex values only where the model supports them, bound to named
  objects ("coat #7A2E2E deep oxblood") and paired with colour names; unbound hex lists are ignored or
  smeared.
- **Length discipline:** if the string needs a second paragraph, it is two styles fighting. Cut to the
  fields that carry recognition; park the rest in the bible (§5) as reference, not prompt text.
- **Structured storage:** a decoded style can be stored as structured fields (a style lock block: medium,
  line, shading, palette roles, light logic, texture, finish, never-list) and serialised per model.
  Schema and serialisation live in `json-prompting.md`; do not duplicate them here.

## 5. Style bible and the six-still test

When a decoded style will be reused — a series, a character world, a campaign — deliver a style bible,
not just a prompt:

- **Fixed style string** (§4), verbatim, plus a **fixed negative** (the never-list as prompt-ready
  exclusions).
- **3–5 anchor stills** that exemplify the look on *different* subjects, so the anchors prove technique
  rather than one lucky subject.
- **Palette** of 5–7 colours with roles; hex only where supported, bound to objects, paired with names.
- **Light logic** (sources, direction habits, shadow colour), **lens/camera behaviour** for photographic
  styles, **texture/grain**, **format** (aspect, resolution habits), **grade** (contrast curve,
  saturation ceiling, black point).
- **World rules** (what exists in this world, material and technology level) and **composition rules**
  (framing habits, negative-space use, detail distribution) — stated as rules, not copied from any single
  reference.
- **Never-list:** the defaults and intrusions this style forbids (§7).
- **Version note:** one line recording what changed from the previous version of the bible and why, so
  drift is auditable.

**Six-still test.** Before locking a bible, generate six stills in the decoded style: a wide, a close-up,
a prop insert, a night scene, the brightest scene the style must survive, and the darkest. A style that
only survives one subject, one distance, or one lighting condition was subject leakage, not decoding —
return to §2, tighten the fields that collapsed, and retest. The prop insert and the extremes are the
honest frames; the hero portrait lies.

## 6. Bleed check (decontamination)

Style references and moodboards carry look, not identity — but they bleed subject matter into outputs if
the fence is weak. After generating, set output and reference side by side and ask:

- Same hand, same technique? → must be **yes**.
- Same character, place, scene, pose, or layout? → must be **no**.

Checklist — the output must not match the reference on any of: hair colour + cut · face shape · outfit
silhouette · signature accessory or prop · setting type (when distinctive) · pose · camera height and
angle · subject placement · signature colour combination. **If the output resembles the reference's
subject, the decode failed** — not the model. Fix in this order: (1) remove subject nouns from the style
string; (2) tighten the do-not-copy fence in the reference labelling (`reference-workflow.md`); (3)
strengthen the technique fields that were too vague to hold the look on their own; (4) change the
invented subject further from the reference's. Never fix bleed by weakening the style until nothing
transfers — that trades leakage for generic output.

## 7. Anti-default specification

A decoded style must name what it **forbids**, not only what it adds. Every model has a statistical-a verage default for each medium — the over-smooth generic finish, stock lighting, decorative garnish,
centred subject, plastic skin, gradient-heavy shading — and an unspecified axis is filled by that
default. So each decode ends with a never-list: the specific defaults this style replaces, written as
checkable exclusions ("no airbrush gradients, no photographic depth of field, no glossy specular skin"),
not taste words ("not generic", "not slop"). The library entries in §9 model this: each ends with what to
keep out, because those intrusions are where stylized prompts slide back into the average. References can
carry defaults too — take a reference's useful decisions and leave its generic finish behind.

## 8. Series locking

- **Within a series,** the style string and invariants are locked **verbatim** across every generation.
  Novelty lives in moment, subject, and composition — never in rewording the style. Synonym-swapping a
  style string between generations ("soft gradient shading" → "gentle blended shadows") causes visible
  drift; verbatim reuse is the discipline, even when the wording feels stale.
- **Across standalone rounds,** ideas are genuinely new: new subjects, new moments, new worlds. A locked
  style string does not license recycled scene ideas, and fresh ideas do not license a reworded style
  string.
- **Change control:** if the style genuinely needs to evolve mid-series, edit the bible, bump its version
  note, and regenerate anchors. Silent per-prompt tweaks are how a series dissolves into near-misses.

## 9. Decoded style library

Peer starting points, decoded by the same protocol, at even depth. Adapt to the image; never paste
unchanged, and never treat any entry as a default — the decode of the actual reference always outranks
the library. Each ends with its keep-out list (§7).

**Japanese TV-anime cel** Digital cel animation frame: unbroken uniform black line of medium weight,
heavier on outer contours · one hard-edged cel shadow tone per colour, shadows shifted cool · large eyes
with dark upper lash line, layered iris, two hard white highlights · nose as small shadow wedge · flat-colour hair in clumped locks with a single band highlight · background in soft unlined painted colour.
Keep out: photographic depth of field, skin pores, gradient-heavy airbrush.

**Hand-painted animation background art** Painted environment: opaque gouache-like layers with visible
soft brush edges · no linework · clouds built from flat colour planes with lit tops · foliage as
clustered brush dabs, not individual leaves · warm sunlight with cool blue-violet shadows · figures, if
any, simple cel shapes small in frame. Keep out: photographic lens terms, uniform sharp detail
everywhere.

**Black-and-white manga** Ink on paper: G-pen line with strong pressure variation · solid black spotting
for hair and deep shadows · screentone dot gradients for midtones · cross-hatching on darker planes ·
speed lines for motion · white paper showing through as highlights. Keep out: colour, grey airbrush
gradients.

**Western comic ink and flat colour** Brush-ink line with bold thick–thin variation · heavy black
spotting carving the shadow side of forms · feathered hatching at shadow edges · flat or two-step digital
colour · squared, angular anatomy with defined muscle planes. Keep out: soft painterly blending, anime
eye construction.

**Clear-line European comic** Uniform thin black line of constant weight everywhere, figures and
backgrounds alike · flat local colour, no cast shadows, no hatching · detailed measured backgrounds with
accurate perspective · simplified rounded faces, dot or small oval eyes. Keep out: shading, gradients,
line variation.

**Stylized 3D animated feature** Stylized 3D render: soft subsurface glow in skin and ears · exaggerated
proportions (large head, large eyes, tapered limbs) · soft-box key with warm bounce · light ambient
occlusion in contact creases · simplified but readable fabric and hair texture · shallow depth of field
on the background. Keep out: photographic skin pores, realistic adult proportions.

**Near-photoreal CG cutscene** Game-engine cutscene render: near-photoreal materials with a clean CG
sheen · modelled hair clumps and cloth with readable simulated folds · cinematic three-point lighting
with shaped speculars · shallow depth of field, slight bloom on highlights · skin smooth with painted
detail rather than pores. Keep out: photographic grain and capture flaws, clay or cartoon simplification.
Note: this is a CG style, not photorealistic capture — name it as such (§1).

**Stop-motion / clay** Handmade stop-motion set: plasticine figures with visible thumbprints and tool
marks · fabric costumes with oversized weave · miniature set with forced perspective · practical lights
giving small hard shadows · slight surface sheen on clay. Keep out: smooth digital surfaces, perfect
symmetry.

**Oil painting, alla prima** Oil on linen: thick impasto in the lights, thin scrubbed darks · visible
directional brushstrokes following form · lost-and-found edges, sharp at the focal point, dissolving at
the periphery · broken colour, warm and cool side by side · canvas weave showing through thin passages.
Keep out: uniform smoothness, digital airbrush gradients, outlines.

**Classical oil, chiaroscuro** Oil on panel: single high window key, deep warm umber shadows swallowing
half the scene · glazed translucent flesh over a warm ground · soft sfumato transitions at form edges ·
restrained earth palette with one rich accent. Keep out: bright saturated fills, modern objects unless
intended.

**Watercolor** Transparent watercolor on cold-press paper: wet-in-wet blooms in the background · hard-e dged dried washes in the foreground · pigment granulation in shadows · untouched white paper as
brightest highlights · loose pencil construction lines left visible. Keep out: opaque white highlights,
heavy black outlines, digital smoothness.

**Gouache editorial illustration** Opaque gouache on toned paper: flat matte colour shapes with slightly
ragged dry-brush edges · limited palette of four or five colours · simplified geometric figures · light
paper texture in large flat fields. Keep out: gradients, glossy highlights, photographic detail.

**Ink wash** Sumi ink wash on absorbent paper: few confident brush strokes, wet edges feathering into the
fibres · tonal range from pale grey wash to dense black · large areas of empty paper as space · a single
small red accent if any colour. Keep out: dense detail, full-frame coverage.

**Graphite or charcoal drawing** Graphite on smooth bristol (or vine charcoal on laid paper): directional
hatching following form · smudged tonal blending in shadows · eraser-lifted highlights · paper grain
catching the medium on raised tooth · loose construction lines at the edges. Keep out: colour, perfectly
uniform tone.

**Woodblock or linocut print** Relief print: bold carved outlines with gouge-mark texture in flat areas ·
limited flat inks (three to five) with slight misregistration · wood-grain texture in large fields ·
stylized patterned water, clouds, and foliage. Keep out: gradients, soft shading, photographic depth of
field.

**Risograph print** Two- or three-colour risograph: spot inks overprinting into new colours · coarse
grain and uneven ink density · slight registration offset between layers · halftone gradients. Keep out:
full-colour photographic rendering, smooth gradients.

**Flat vector editorial** Flat vector illustration: geometric simplified figures, no outlines · limited
palette with one accent · depth through overlapping flat shapes and stepped value bands · fine grain
overlay on large fields · exaggerated long limbs, small heads. Keep out: gradients-as-shading, glossy
highlights, lens terms.

**Pixel art** Pixel art at a fixed low resolution: hard pixel grid, no anti-aliasing · limited indexed
palette of around 16–32 colours · dithering for gradients · single-pixel highlights · outlines one pixel
wide, coloured darker than fill. Keep out: blur, smooth gradients, subpixel detail.

### Photographic families (decoded)

**Editorial fashion** — 80–110mm with gentle focus falloff, hard strobe or bare sun as key, clean but
textured location, deliberate pose with tension in hands and neck, bold limited palette, skin texture
retained.

**Documentary / street** — 28–35mm, deep-ish focus at f/5.6–8, available light only, candid off-grid
framing with an edge crop and slight horizon tilt, passersby half in frame, grain from fast film or high
ISO. Technique variables are capture system, exposure flaws, and observational framing — never the people
or places photographed.

**Analog snapshot** — compact-camera direct flash, hard flash falloff into a dark background, slight red-eye or blown highlights on near objects, warm consumer-film colour, a date stamp only if the user wants
it.

**Motion-picture still** — staging with wide lateral spacing between elements, practical lights in frame,
a foreground occluder, subject off-centre, a named grade (crushed blacks, teal shadows, warm skin),
shallow focus with oval out-of-focus shapes. "Cinematic" alone decodes nothing; name the variables.

**Studio product** — large softbox key from one side with a hard edge light from the back, a flag shaping
a gradient on the background, raking light for texture, a contact shadow, macro detail on the material.
