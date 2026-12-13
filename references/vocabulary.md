# Vocabulary: Words as Decisions

Vocabulary exists to make observable decisions, not to decorate. Every word in a prompt must
change a pixel-level decision — what is in the frame, where it sits, what it is made of, how
light hits it, what is excluded — or be cut. Synonyms and prestige words are dilution: they
spend the model's attention and return the statistical average. For what to purge see
`banned-vocabulary.md`; both files share the boundary test below.

## Contents
Doctrine and budget · The boundary test · Subject and casting · Wardrobe · Set and material
· Composition and space · Camera and capture · Light · Palette · Texture and imperfection ·
Style and medium · Text · Locked blocks · Exclusions, positives first

---

## Doctrine: one decision per clause, bound to its object

- **Bind every quality to the thing that carries it.** "The coat is oxblood wool, matte,
  heavy drape" is three decisions. "Stylish elegant outfit" is zero.
- **One decision per clause.** A clause deciding subject, light and mood at once decides
  none of them cleanly. Split it; each clause names its object and its fact.
- **Legibility first; complexity is decision density.** Vocabulary serves the one-glance
  read — subject identifiable, action clear, one visual path. A dense prompt is one where
  every clause closes a question the model would otherwise answer with a default.
- **Never invent jargon.** Real terms from photography, cinematography, illustration, print
  and design — things you could point a camera at or mix on a palette.

## Budget: length pays only as constraints

Vendor guidance: roughly 30–80 words for terse models (FLUX-class), 100–300 for verbose ones
(GPT Image-class); complex briefs (multi-subject staging, exact text, layout systems) run
higher. Not a target to fill. Extra length pays only as constraints: counts ("three chairs,
one overturned") · spatial relations ("the sign above and behind her left shoulder") ·
layout and frame fractions · exact text in quotes with hierarchy and placement · materials
and condition · invariants across a series · exclusions, short and targeted. Cut the
adjective, keep the constraint. Per-model behaviour: `model-dialects.md`.

## The boundary test: technical shorthand

A technical term is **allowed** when it predicts a visible consequence *and* is paired with
that consequence in the same breath:

- film stock → grain, halation, contrast, colour cast · focal length → perspective
  compression, background scale, facial distortion · aperture → focus falloff: what is
  sharp, what melts, how fast
- shutter behaviour → motion blur, frozen action, ghosting · print process → dot structure,
  misregistration

A term is **banned** when it is prestige vocabulary with no visible decision behind it:
"cinematic", "8K", "masterpiece", "ultra-detailed" as free-floating quality claims. Numbers
that change nothing get cut One line: *name the term, then name what it does to the picture;
if you cannot name the second, delete the first.*

---

## Subject and casting

Cast a specific person, never a category — "a woman" is a placeholder the model fills with
its average.

- **Age band, as a range or a life fact:** "late forties" · "a teenager in a school uniform
  two sizes too big" · "seventyish, still working the stall alone".
- **Physicality:** build and where the weight sits · height relative to the set (doorframe,
  counter, another figure) · hands that show work · posture as habit, not pose.
- **Hair and skin specifics:** texture, length, parting, grey distribution, how it is kept
  or not kept · skin tone named plainly · freckles, moles, scars, sun damage, uneven tone.
  Two or three named specifics beat any beauty word.
- **Expression, gaze, history cue:** mechanics, not emotion labels (see Acting); gaze target
  named — at the lens, past it, down at the hands. Plus one visible fact implying a past: a
  wedding ring worn on a chain, a name patch removed leaving stitch holes, a repaired boot.
  One cue, not a biography.
- **Generic beauty vocabulary is banned as decision-free:** "beautiful", "stunning",
  "perfect features", "flawless". It breaks originality (every subject converges on the same
  average face) and character consistency (nothing specific to hold across a series).
- **Counts and relations for groups:** exact number, who is nearest the lens, who occludes
  whom, who looks where. Uncounted crowds dissolve into mush.

### Acting: face, hands, body

Write the mechanics; the emotion follows.

- **Brows:** inner brows raised and pinched (grief, worry) · lowered and drawn together
  (anger, focus) · one brow lifted (doubt) · relaxed, lids heavy (exhaustion)
- **Eyes:** lower lids tensed (suspicion, a real smile) · unfocused, staring through things
  (shock) · darting sideways · wet lower lids · squinting against light · closed, lids
  fluttering
- **Mouth:** lips pressed thin · corners pulled down · lower lip caught under the teeth ·
  half open mid-breath · closed smile pulled to one side, eyes not joining in · jaw
  clenched, masseter bulging
- **Breath and throat:** nostrils flared · a swallow caught mid-throat · breath fogging in
  cold
- **Hands:** knuckles whitened on a grip · thumb worrying at an edge · fingers hovering, not
  touching · palm flat against glass · hand half over the mouth · fist loosely curled at the
  thigh
- **Body and weight:** weight on the back foot · hip leaning on a counter · shoulders rolled
  forward · spine straight, chin up · mid-stride, back heel lifted · slumped, elbows on
  knees · twisting at the waist to look back

## Wardrobe

Garment + cut + fabric + condition — "outfit" alone decides nothing.

- **Garment and cut:** named item, silhouette, fit (oversized, tailored, cropped,
  floor-length), closure, sleeve and collar facts.
- **Fabric and behaviour:** wool with heavy drape · thin cotton clinging in heat · stiff
  denim holding a crease · knit pilling at the elbows.
- **Condition and wear:** faded at the shoulders · repaired cuff · mud to the shin · pressed
  and new · one button missing.
- **Colour bound to garment; no visible logos.** The palette role lives on a named item
  ("rust only on the scarf"), never floating over the look. Where branding would appear,
  state it away as a positive fact: "plain unbranded work jacket, no visible logos".

## Set and material

- **Set material + wear:** the room is decisions, not backdrop — "limewashed plaster,
  scuffed at chair height", "tarred planks", "chipped enamel over steel". Surface and wear
  state together.
- **Story objects:** the detail that says someone lives here — a half-eaten meal going cold
  · shoes kicked off by the door · a phone face-down · a sticky note curling at the corner.
  One or two, placed, not listed.
- **Specific part, not category:** "a city", "a forest", "a room" alone are placeholders.
  Name the part in frame: the loading dock behind the market, the treeline at the field's
  edge, the corner by the sink.
- **Support and contact:** objects rest on, hang from or lean against something — floating
  objects are a slop tell.

## Composition and space

Zone + relationship + scale + occlusion. Full craft: `composition.md`.

- **Zones:** foreground / midground / background, each with named content or a deliberate
  emptiness. An unnamed zone gets filled with defaults.
- **Relationships:** above, behind, occluding, framed by, reflected in, dwarfed by, aligned
  with. "Next to" is the weakest relation; prefer verbs of overlap and scale.
- **Scale as frame fraction:** "the figure under a tenth of the frame height" · "the face
  filling the left half" · "headroom of one head-height". Frame fractions survive across
  aspect ratios; absolute sizes do not.
- **Occlusion phrasing:** "seen past the out-of-focus shoulder in the right foreground" ·
  "through the gap in the shelving" · "half-hidden by the doorframe".
- **Subject orientation (separate from camera angle):** head straight-on (confrontational —
  and the model's fallback when nothing is said) · head turned 20–45° (dimensional) · full
  profile (sculptural, detached) · head turned, gaze back at the lens (tension) · gaze
  averted from head direction · chin down (vulnerability, menace) vs chin lifted (defiance)
  · shoulders angled, torso twisted (energy).
- **Negative space as a decision:** "clear empty wall occupying the right two-thirds" —
  stated, sized, kept clear, not left to chance.

## Camera and capture

Every term passes the boundary test or it does not ship: term + visible consequence.

- **Focal length as perspective:** 24mm (expansive, distorts close faces, deep context) ·
  35mm (natural, documentary) · 50mm (neutral, the stock default — say so only when
  neutrality is the decision) · 85mm (compressed planes, background looming larger) · 100mm
  macro (texture detail) · 135–200mm (flattened, observed from a distance, stacked planes).
- **Shot size:** extreme close-up · close-up · medium close-up · medium · medium-full /
  cowboy · full · wide · extreme wide · insert / macro.
- **Height, tilt, angle:** height always concrete — a few centimetres off the floor · ankle
  · knee · waist · chest · standing eye level · just above head height · second-floor window
  · overhead · aerial. Tilt up / level / down / Dutch (rolled horizon — only with a reason
  the frame shows). Angle: frontal · three-quarter front · profile · three-quarter back ·
  from behind · over the shoulder.
- **Focus as falloff:** eyes sharp, ears already soft, background melted to discs · deep
  focus (everything sharp, staging in depth) · one plane sharp with the story in the blur ·
  soft focus (diffused, highlights blooming). Aperture figures (f/1.4 razor-thin, f/2.8
  forgiving portrait zone, f/8 deep editorial) only attached to the falloff they produce.
  Shot size, lens and depth of field must agree physically — a 24mm with razor-thin bokeh is
  a generated-image tell.
- **Shutter behaviour:** motion blur on the subject, static background (speed) · panning
  blur (subject sharp, world streaked) · long exposure (water smoothed, crowds ghosted) ·
  frozen mid-action, no blur (flash or fast shutter — say which light proves it).

## Light

Lighting is a diagram, not a mood: source, position, hardness, fill/ratio, temperature,
shadow edge and density, highlight behaviour. Mood words only tied to light, palette,
posture or setting.

- **Source, named and motivated:** practicals visible in frame (lamps, neon signs, screens,
  candles) · window light · firelight · screen glow on a face · headlights through rain · a
  fridge door opening. Light with no source is the sourceless even glow that marks generated
  images.
- **Position:** key from upper left or right · underlit (campfire, phone screen) · backlit
  (silhouette, haloed hair) · top-lit (interrogation, noon) · side-lit (texture, grit) ·
  three-quarter back (rim plus a sliver of face).
- **Hardness and shadow edge:** hard (sharp shadow edges — noon sun, bare bulb, small
  source) · soft (graded edges — overcast, window, large diffused panel) · dappled (through
  leaves or blinds). Shadow density: inky vs lifted.
- **Fill and ratio:** high key-to-fill ratio (deep shadows, detail lost on the dark side) ·
  low ratio (open, even) · negative fill (a black flag deepening the shadow side) · bounce
  (a white wall lifting shadows) · falloff (bright near the source, dropping fast with
  distance).
- **Named setups** (craft terms, each already a diagram): Rembrandt (triangle of light on
  the shadow cheek) · butterfly / paramount (symmetrical, shadow under the nose) · split
  (half lit, half dark) · loop (small nose shadow) · rim / edge (bright outline against a
  dark ground) · clamshell (key above, fill below).
- **Temperature:** tungsten amber (interiors) · sodium-vapor orange (street at night) ·
  fluorescent green (institutional) · blue hour · golden hour (low warm sun — a decision,
  never a default) · overcast daylight (soft, desaturated) · mixed sources (warm practical
  against cool window).
- **Highlight behaviour and exposure register:** highlight rolloff (soft shoulder vs hard
  clip) · halation bloom · specular points on skin, glass, wet ground. High-key (bright,
  minimal shadow) · low-key (dark, selective light) · silhouette. Separation: rim · value
  contrast · temperature contrast · light pool behind the head.
- **Light in air:** beams through dust or fog only with a named source, a named medium and a
  stated visibility distance. Atmosphere is a material: wind-driven snow streaking through
  beams · low fog swallowing the midground · rain as diagonal texture on glass · dust in a
  shaft of sun · breath visible in cold.

## Palette

- **Colour name + role + surface.** Every colour gets a job — dominant, secondary, rationed
  accent, or forbidden — and a material it lives on: "bone plaster walls dominant, slate
  roof secondary, rust rationed to the scarf, no saturated blue anywhere".
- **Limited palette:** three to five named colours with roles beats a rainbow of adjectives.
  Near-monochrome and selective saturation (one element hot, the rest muted) stated as
  decisions. Starting points: teal shadows/warm skin · amber/emerald · khaki/steel · sodium
  orange/cyan shadow · bone/rust/slate.
- **Grade moves:** crushed blacks (inky shadows) · lifted blacks (soft shadow floor) ·
  bleach bypass (silvery, desaturated, high contrast) · cross-processed (shifted hues) ·
  duotone (two inks) · warm slide-film saturation. A grade is a shadow/highlight behaviour,
  not the phrase "color graded".
- **Hex codes** only where the dialect supports them, only bound to a named object, always
  paired with the colour name so the decision survives on models that ignore codes: "the
  door, deep oxblood red (#4A0E12)". A bare hex list renders literally or not at all. See
  `model-dialects.md`, `json-prompting.md`.

## Texture and imperfection

Name the surface, its wear state, and its behaviour under the stated light. Never
"detailed".

- **Materials with wear:** cracked leather · chipped enamel · sun-bleached wood ·
  rain-streaked concrete · brushed steel · velvet absorbing light · wet asphalt throwing
  reflections · rust blooming at seams · frost on a window · peeling wheatpaste posters ·
  pilled wool · frayed denim hems · scuffed sneaker toes · fingerprint smudges on glass.
- **Surface under light:** matte surfaces swallow the key; glossy ones return it as a hard
  specular point; wet surfaces mirror the source. Texture and light vocabulary are one
  system.
- **Skin — the highest-leverage anti-plastic instruction.** Texture by zone: visible pores,
  fine lines, peach fuzz, freckles, moles, faint stubble, redness at the nose and cheeks,
  uneven tone, small blemishes; finer under the eyes, coarser on the nose. Two or three
  named imperfections beat "natural" every time — "flawless" is the strongest slop trigger.
- **Capture imperfections, placed:** grain structure (fine 35mm vs heavy pushed grain in the
  shadows) · halation around highlights · a slight focus miss on the near hand, eyes still
  sharp · exposure flaw (one blown window, shadow side falling to black). Place imperfection
  where it does not obscure the subject read — grit on the edges, clarity on the subject.
- **Anti-slop tells to specify against:** poreless symmetric skin · sourceless even light ·
  tidy sets with no wear or story objects · hyper-sharp everything, foreground to horizon ·
  dissolving background logic (stairs to nowhere, windows opening onto walls) ·
  statistical-average perfection. Each tell is countered by a positive decision above, not
  by an adjective.

## Style and medium

Style is technique: line, shading, proportion, palette logic, edge handling, texture,
background treatment. A style reference contributes rendering technique only — never its
subject matter, characters, clothing or composition. Full axes: `style-dna.md`.

- **Medium decoded, never labelled:** "digital painting", "anime style", "painterly" are
  labels, not decisions. Write the line weight and behaviour, the shading system, the edge
  handling, the surface the marks sit on.
- **Print processes as visible facts:** offset litho · screenprint with visible halftone
  dots · risograph grain and misregistration · wheatpaste texture · newsprint dot gain ·
  debossed letterpress bite — each paired with its dot, grain or registration behaviour.
- **Design movements** (craft terms, always paired with their visual facts): Swiss
  International Typographic Style (strict grid, type carries hierarchy) · Bauhaus
  (geometric, primary colours) · constructivism (diagonals, red/black, photomontage) · art
  deco (symmetrical geometry, gold and black) · minimal Japanese poster tradition (vast
  negative space, one accent) · 1990s rave flyer (warped type, neon clashes) · brutalist
  graphic design (raw, heavy, unpolished).
- **Era and process (opt-in only — the image must call for it).** Film stocks as looks,
  always followed by the look they produce: Kodak Portra 400 (warm skin, fine grain, soft
  highlight rolloff) · Kodak Gold 200 (snapshot warmth) · Fuji Velvia 50 (hyper-saturated
  landscape) · CineStill 800T (tungsten night film, red halation around lights) · Ilford HP5
  (medium-contrast black-and-white grit) · Kodak T-Max 100 (fine-grain, clinical). Period
  artifacts (VHS tracking, CRT scanlines, instant-film border) only when the format is the
  subject.

## Text

Full system: `text-in-image.md`; the vocabulary:

- **Exact copy in quotes**, spelled as it must render, line breaks stated.
- **Hierarchy and placement band:** hero line → supporting line → small tracked-out caps →
  footer row, relative sizes decided; placed in a named zone (top third, lower-left block,
  centred over negative space) kept clear of the subject or deliberately overlapping it.
- **Type treatment:** weight (hairline, regular, black) · case (tight-tracked caps, sentence
  case) · spacing (tracked out, tight) · alignment (flush left, centred, justified block) ·
  typeface character (high-contrast fashion serif, condensed collegiate, grotesque sans,
  hand-lettered script, stencil, geometric display).
- **Type-image layering and QA:** figure in front of the headline · headline in front of the
  figure · type cropped by the frame edge · outline-only type · type as the structural
  block. Readable from six feet away · clear margins · no gibberish text · no fake logos ·
  one idea per poster.

## Locked blocks: verbatim discipline

- **Build reusable locked blocks:** an identity block (casting specifics, wardrobe
  invariants, history cue) and a style block (medium axes, palette roles, light diagram),
  pasted verbatim into every prompt in the series. State invariants as invariants: "the same
  scar through the left eyebrow in every frame".
- **Synonym rotation is drift.** "Oxblood wool coat" → "burgundy jacket" → "dark red
  outerwear" is three different garments. Exact wording is the only continuity mechanism.
- **Change one variable per iteration.** Edit the clause that owns the miss; leave the
  locked blocks untouched so the fix is attributable.

## Exclusions, positives first

- **Positive replacement first:** "empty street, solitary subject, clear negative space"
  before — and usually instead of — "no crowd".
- **Negatives short, targeted, paired.** Each exclusion names one failure beside its
  positive anchor: not just "no plastic skin" but "visible pores, faint redness at the
  nostrils". Long negative lists dilute, and on models without a real negative channel they
  can summon the excluded thing by naming it at length.
- **Real negative channels are rare:** Midjourney `--no` and older Recraft are the
  exceptions. Everywhere else exclusion language is semantic — a constraint sentence the
  model interprets, not a filter. Few, concrete, paired. Per-model mechanism:
  `model-dialects.md`.
- **Slop tells worth excluding when the image risks them:** plastic skin, waxy faces ·
  over-smooth surfaces · generic stock expressions · gibberish text · floating objects ·
  extra fingers, melted hands · lens flare with no source · painterly mush where a
  photograph was asked for · subject centred and facing the lens (when not intended).
- **The oppositional pattern:** blunt negatives pull against commercial defaults — *not
  glossy, not staged, no studio strobe, no ring-light catchlights* — paired with its
  positive replacement. Let negatives bend to intent. Exclusion clauses may name banned
  tropes; naming them is their job.
