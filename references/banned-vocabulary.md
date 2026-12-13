# Banned Vocabulary: The Purge

Words that describe a quality tier, a feeling, an attribution or an intention instead of a
picture. Every banned word fails the same test: it changes no pixel-level decision, so the
model fills the gap with its statistical average — and the average is slop. Scan the **final
prompt text** against every category before delivery. One hit is a failed gate. A ban
without a replacement is incomplete: each category states the move that replaces the word.
For the positive vocabulary, see `vocabulary.md`; both files share the boundary test below.

## Contents
Purge doctrine · The boundary test · A. Decision-free quality claims · B. Prestige synonyms,
intensifiers, hedges · C. Mood floaters · D. Generic beauty · E. Vague technical words · F.
Meta-language and abstractions · G. Names and attribution · H. Stock-trope labels · I.
Stock-pose and placeholder phrasing · J. Fake precision and literal syntax · Positives first
· Final-pass checklist

---

## Purge doctrine

- **Delete is a decision too.** Most banned words need no replacement word; they need the
  clause they were padding to either carry a real constraint or disappear. Quality comes
  from decisions, not adjectives.
- **Decode, don't swap.** Replacing "cinematic" with "filmic" or "stunning" with "gorgeous"
  is synonym rotation — the same zero decisions in a new coat. Every fix below converts the
  word into visible facts or removes it.
- **Legibility is the arbiter.** A word that does not sharpen the one-glance read is
  dilution, whatever tier it claims.
- **Exclusion clauses are exempt.** A negative ("no lens flare", `--no 3d render`) may name
  a banned trope or term; naming it is the job. Everywhere else the scan is absolute.

## The boundary test: technical shorthand

A technical term is **allowed** when it predicts a visible consequence *and* is paired with
that consequence in the same breath: film stock → grain, halation, contrast behaviour ·
focal length → perspective compression and background scale · aperture → focus falloff ·
shutter → motion blur or frozen action · print process → dot structure, misregistration. It
is **banned** when it is prestige vocabulary with no visible decision: "cinematic", "8K",
"masterpiece", "ultra-detailed" as free-floating quality claims. Numbers that change nothing
get cut. One line: *name the term, then name what it does to the picture; if you cannot name
the second, delete the first.* This test overrides any older habit — a stock, lens or
process name standing alone is a category A hit, however expert it sounds.

---

## A. Decision-free quality claims → delete, spend the words on constraints

No replacement word. If the clause still needs content, give it a count, a material, a
spatial relation or an exclusion.

masterpiece · best quality · high quality · top quality · award-winning · professional ·
professional photography · trending on [anything] · featured on [anything] · highly detailed
· ultra-detailed · hyper-detailed · intricate details · extremely detailed · insane detail ·
sharp focus · perfect · flawless · amazing · incredible · magnificent · exquisite · polished
· premium · luxury (as a bare adjective) · high-end · state of the art · world-class ·
museum quality · studio quality · photorealistic · hyperrealistic · ultra-realistic ·
realistic · lifelike · true to life · HDR · ray tracing · global illumination · octane
render · unreal engine · redshift · v-ray · 3D render (as a quality claim) · CGI · RTX

Note "photorealistic": write the photographic apparatus — lens behaviour, falloff, light
diagram, capture medium — and the model renders a photograph.

## B. Prestige synonyms, intensifiers, hedges → delete or quantify

Synonyms for quality are the same claim repeated; intensifiers claim a quantity they refuse
to state; hedges ask the model to decide for you.

elegant · sleek · stylish · refined · sophisticated · tasteful · classy · chic · fancy ·
very · extremely · super · ultra- · hyper- · highly · incredibly · insanely · truly · deeply
· utterly · absolutely · perfectly · somewhat · kind of · a bit · rather · quite · really

Replacement move: name the fact the synonym was gesturing at ("elegant" → "oxblood wool
coat, matte, heavy drape, no visible logos") or state the quantity ("fog thick enough to
hide the far end of the pier", not "very foggy"). If neither is available, the word was
decoration — delete it.

## C. Mood floaters → decode into light, palette, posture, setting; then delete

A mood word is a compressed decision. Ask what would have to be in the frame for a viewer to
feel it, write those facts, delete the word. Pick the decodes that fit the intent — never
stack all of them. Mood survives only tied to observable causes.

| Mood word | Decode into (pick what fits) |
|---|---|
| cinematic | focal length + focus falloff · motivated practical sources · a named grade · staging (foreground occluder, off-center subject) |
| dramatic | key-to-fill ratio · what is lit and what the shadow swallows · a hard source · what is at stake in the frame |
| moody | low-key exposure · haze or rain · coloured spill from a practical · wet or reflective surfaces |
| epic / grand | scale contrast — a small figure against a vast named structure — plus the story that earns the scale |
| dynamic / energetic | the motion: what moves, which direction, blur vs frozen, a diagonal axis, foreshortening |
| intense | clenched jaw, whitened knuckles, hard rim light, a tight crop |
| dreamy / ethereal | the diffusion mechanism — halation, lifted blacks, pastel grade, shallow focus falloff |
| gritty / raw | grain structure, sweat, grime, worn surfaces, hard unflattering top light |
| eerie / creepy | underlighting, an empty doorway, a figure too still, a Dutch angle, sickly fluorescent green |
| cozy / warm | a tungsten practical, a low ceiling, knit or wool, steam from a cup, a small light pool in a dark room |
| melancholic / lonely | a small figure in negative space, overcast flat light, desaturated cool palette, subject turned away |
| powerful / heroic | low camera tilted up, figure filling the frame height, rim light, planted stance |
| serene / calm | level horizon, soft directional light, slow water, restrained palette, open negative space |
| nostalgic / retro / vintage | the specific era and process — "1990s compact-camera flash, date stamp", "1970s offset print, misregistered inks" |
| futuristic | specific materials and forms — brushed titanium, frosted polycarbonate, cold LED strip light |
| surreal / dreamlike | the specific impossibility, stated plainly — "the staircase continues into the sky above the roofline" |
| magical / whimsical | the specific phenomenon and its light — "fireflies at knee height, each lighting a small circle of grass" |
| aesthetic / vibe / -core | decode into palette, materials, light and wardrobe — or delete |
| emotional / poignant / haunting / evocative / captivating / mesmerizing / striking / iconic / timeless / legendary | no decodable content — show the physical facts of the moment, delete the word |

## D. Generic beauty → casting specifics

beautiful · stunning · gorgeous · breathtaking · perfect features · flawless skin · handsome
· pretty · cute (as a casting decision) · model-like · attractive

These break originality (every subject converges on the average face) and character
consistency (nothing specific to hold across a series). Replacement: age band, physicality,
hair/skin specifics, expression mechanics, one history cue — "late forties, grey at the
temples, freckles across the nose". See `vocabulary.md`.

## E. Vague technical words → specify the diagram

These sound technical but carry no decision until specified. Each fails the boundary test as
written; each passes once its consequence is stated.

| Word | Specify |
|---|---|
| dramatic / cinematic / studio lighting | source, position, hardness, temperature: "single bare bulb above and behind, hard shadow down the face" |
| soft / natural / good lighting | which soft source: "overcast window light from frame left, white wall bouncing fill" |
| warm / cool / vibrant / rich / muted colours | the named palette with roles and surfaces: "rust, bone, slate — rust only on the scarf" |
| color grading / graded | the grade itself: "crushed blacks, teal shadows, warm skin held neutral" |
| depth of field / shallow DOF | what is sharp, what falls off, how fast: "eyes sharp, ears soft, background lights as large discs" |
| bokeh | only when falloff is a real decision — name the source of the out-of-focus shapes |
| volumetric lighting / god rays | only with named source and medium: "morning sun through a dusty barn gap, beams in the hay dust" |
| lens flare | only with an in-frame source that causes it |
| film grain / grain | only when the capture medium calls for it, named: "fine 35mm grain", "pushed grain in the shadows" |
| glow / glowing | a source and what it illuminates: "the phone screen lights her chin and fingers" |
| neon | the specific sign, its colour, what it spills onto |
| texture / textured | the named material and wear: "pitted cast iron", "cold-press paper tooth" |
| detailed background | the background's specific content and treatment |
| crisp / clean | the mechanism: "uniform medium-weight ink line, no feathering" |
| dramatic / interesting angle | camera height, tilt and lens behaviour |
| good / balanced composition, rule of thirds | the actual placement: "subject lower-right, street receding to the upper left" |
| symmetrical / centered | only when symmetry is the meaning — then say what breaks it |
| dynamic pose | the action, the weight, the diagonal |
| digital art / illustration / concept art / artwork | the medium decoded: line, shading, edge handling, surface (see `style-dna.md`) |
| anime / cartoon / comic / painterly style | decode into Style DNA axes |

## F. Meta-language and abstractions → rewrite as visible fact

Models cannot render intentions, symbols or instructions to a viewer. Every one of these is
a clause doing nothing.

conveys · evokes · captures the essence of · a sense of · a feeling of · an air of ·
symbolizing · representing · a metaphor for · tells a story · storytelling · narrative · the
viewer · draws the eye · invites · suggests · hints at · emphasizes · highlights (about
meaning) · the image should · the image feels · mood: · vibe: · energy: · theme: · concept:
· as if · seems to · appears to (about a feeling) · emotional depth · visual interest ·
visual impact · eye-catching · pops · stands out

Rewrite: "conveying a sense of loneliness" → "a single figure at the far end of an empty
platform, under a tenth of the frame height, the nearest bench empty in the foreground".

## G. Names and attribution → rebuild as Style DNA

Never in a prompt:

- artist, illustrator, photographer, director or cinematographer names
- show, film, game, book, franchise, character or studio names
- platform names: ArtStation, DeviantArt, Pixiv, Behance, Pinterest, Instagram, Dribbble
- camera body and brand flexing: "shot on ARRI", "Hasselblad", "Leica look", "IMAX"
- attribution phrasing: in the style of · style of · inspired by · à la · reminiscent of ·
  in the manner of · like [name] · -esque · -inspired

A style reference contributes technique only — never subject matter. Rebuild every name as
Style DNA axes (`style-dna.md`): line, shading, proportion system, palette logic, edge
handling, texture, background treatment. If deleting the name would lose the look, the axes
are not written yet.

**Allowed craft terms** (fixed technical meaning, not attribution) — still bound by the
boundary test, paired with the visual facts they stand for: Rembrandt lighting · Dutch angle
· chiaroscuro · sfumato · impasto · alla prima · ligne claire · screentone · halftone ·
risograph · woodblock · linocut · sumi ink wash · art nouveau · art deco · Bauhaus · Swiss
International Typographic Style · constructivism. Film stocks only as an opt-in era
decision, followed by the look they produce ("Portra 400 — warm skin, fine grain, soft
highlight rolloff"); a stock name standing alone is a category A hit.

## H. Stock-trope labels → only when the brief asks, then specified

The model's favourite garnish. These appear only if the brief asks for them — and then as
specific, motivated decisions with a source, a place and a reason, never as atmosphere
filler.

glowing eyes · floating particles, sparkles or orbs everywhere · swirling energy or magic
auras · lens flare without an in-frame source · neon rim light on everything ·
teal-and-orange by default · golden-hour sunset by default · god rays by default ·
rain-soaked neon street by default · fog-machine haze · holographic UI panels · symmetrical
wings · cherry blossom petals or butterflies drifting by default · hair blowing in wind
nothing else shows · the over-the-shoulder glance into the lens · perfect white smile ·
poreless skin · everything wet and glossy · shallow focus on everything · hero on a cliff
edge · silhouette before a giant moon · floating debris · a sword planted in the ground ·
smoke curling up from nothing · tidy sets · hyper-sharp everything · dissolving background
logic

Replacement move: if the trope is not the subject, cut it and spend the clause on a story
object, a wear state or a spatial relation. If it is the subject, specify it until it stops
being stock — whose sword, planted where, in what ground, lit by what.

## I. Stock-pose and placeholder phrasing → replace with a decision

- "posing", "standing", "sitting" alone → the action and the weight: "leaning her hip on the
  counter, peeling a clementine with her thumbnail"
- "looking at the camera" → a named gaze target, or a deliberate confrontation stated as
  such
- "smiling" → the mechanics: "a closed-mouth smile pulled to one side, eyes not joining in"
- "a man", "a woman", "a person", "a girl" with nothing else → age band, build, at least two
  identifying details
- "in the background", "background" alone → the specific background content, zoned
- "outfit", "clothes" alone → garment, cut, fabric, condition
- "a city", "a forest", "a room" alone → the specific part of it in frame

## J. Fake precision and literal syntax → numbers must decide; syntax must belong

Numbers that change nothing are prestige in digits. Syntax pasted into the wrong channel
renders as literal marks in the image or is ignored while eating budget.

- **Resolution and spec flexing:** 8k · 4k · 16k · HD · UHD · high-res · 300dpi · "shot at
  f/1.2" with no falloff stated · focal lengths with no perspective consequence. Delete, or
  attach the visible consequence (boundary test).
- **Unbound hex codes:** a bare hex list, or a code with no object. Bind it and pair it with
  a colour name: "the door, deep oxblood red (#4A0E12)" — and only where the dialect reads
  codes (`model-dialects.md`, `json-prompting.md`).
- **Labels in prose prompts:** "mood:", "style:", markdown headers, JSON keys in a prose
  channel. Write the sentence the label was summarising; structured channels follow their
  schema (`json-prompting.md`).
- **Foreign parameter syntax:** another model's flags (`--ar`, `--v`, seed or CFG values) in
  a prompt for a model that does not parse them. Parameters live in the parameter channel of
  their own dialect, never in the prose.
- **Invented text furniture:** fake logos, gibberish signage as "text in background". Real
  copy is quoted exactly (`text-in-image.md`); the rest is stated away — "plain wall, no
  signage, no visible logos".

## Positives first: how exclusions are written

Describe the wanted state; exclusion is the backstop, not the brief.

- **Positive replacement first:** "empty street, solitary subject, clear negative space"
  before — and usually instead of — "no crowd". The positive decides what fills the frame;
  the negative only forbids.
- **Negatives short, targeted, paired** with their positive anchor: not just "no plastic
  skin" but "visible pores, faint redness at the nostrils". Long negative lists dilute
  attention, and on models without a real negative channel they can summon the excluded
  thing by naming it at length.
- **Real negative channels are rare:** Midjourney `--no` and older Recraft are the
  exceptions. Everywhere else exclusion language is semantic — a constraint sentence, not a
  filter. Few, concrete, paired; per-model mechanism in `model-dialects.md`.
- **The oppositional pattern** still works against commercial defaults — *not glossy, not
  staged, no studio strobe, no ring-light catchlights* — paired with the positive state that
  replaces it, and bent to intent: never ban soft light on a portrait that needs it.

## Final-pass checklist

Run on the final prompt text, in order, before delivery. This is the purge the quality gate
enforces (`quality-gate.md`); a single unreplaced hit fails the gate.

1. **Adjective audit.** Every adjective and adverb: could you point at it in the frame? If
   not, apply its category fix.
2. **Category scan A–J.** Quality claims deleted, mood decoded, beauty replaced with casting
   specifics, technical words specified.
3. **Boundary test.** Every stock, lens, aperture, shutter and process term paired with its
   visible consequence. Every number deciding something. Anything standing alone is cut.
4. **Names and labels.** None in the prose channel; style rebuilt as technique axes.
5. **Tropes and placeholders.** No stock garnish the brief did not ask for; no placeholder
   nouns ("a woman", "outfit", "background") left undecided.
6. **Exclusions.** Positives first; negatives short, targeted, paired; real channel only
   where the dialect has one.
7. **Re-read once more for F and G.** Meta-language and attribution hide inside otherwise
   good sentences.
8. **Master rule.** Every remaining word is a checkable visual fact, or it is cut.
