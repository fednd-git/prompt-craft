# Composition — the Anti-Flat System

Framing is a decision, never a default. Every prompt positions the camera, places the subject, builds a
foreground-to-background stack with at least one overlap, and names the mechanisms that make it read as space. This
applies to every style equally: photographic, cel, painterly, 3D, flat graphic, ink, collage.

Three laws govern everything below:
- **Legibility first.** Every framing decision passes the one-glance test: subject, action, and light direction read
  instantly, even at thumbnail size. Novelty never overrides legibility. The frame is a place the viewer is standing —
  off-centre subject, purposeful negative space, a foreground obstruction to look past or through, stacked depth, one
  clear visual path, space implied outside the crop.
- **Style reference = style only.** A reference contributes rendering technique — linework, shading, texture, medium,
  palette behaviour — never its subject, characters, clothing, environment, or composition. Every prompt invents
  original subjects in original places.
- **Complexity is decision density, not word count.** A short prompt where every clause decides something visible beats
  a long prompt of adjectives. Spend the model's budget on decisions; cut any clause that changes nothing in the
  picture.

## Contents
1. Decision order · 2. Frame shape · 3. Subject: casting, placement, scale, orientation ·
4. Depth stack · 5. Foreground library and occlusion · 6. Camera · 7. Light ·
8. Palette, value, eye path · 9. Anti-defaults · 10. Idea and moment · 11. Spatial language ·
12. Recipes, multi-figure, style notes · 13. Pipeline · 14. Worked briefs · 15. Anti-flat check

## 1. Decision order — purpose before description

Composition is decided before any descriptive clause is written. In order:
1. **Deliverable and use.** What is this image for — poster, cover, editorial spot, character sheet, product hero,
   social crop? The use decides shot size, copy space, safe margins, and how much environment the frame can carry.
2. **One-glance message.** The single thing a viewer gets in one second, stated as a moment, not a topic: not "a
   lighthouse" but "a keeper hauling the lamp-room door shut against the wind." If the message needs a paragraph, the
   shot is wrong.
3. **Restrictions.** Forbidden colours, banned content, required empty zones, no visible logos, type planned or not.
   Restrictions are composition inputs, not afterthoughts — they move subjects and reserve bands of the frame.
4. **Frame shape** (section 2), then subject, placement, depth, camera, light, palette — in that order. Texture and
   finish come last.

**Front-load the prompt in the same order.** Deliverable, subject, action, and layout before texture and finish.
Non-negotiables first. One decision per clause, bound to its object — "the red door, left third, half open" decides
three things about one object; "red, moody, cinematic" decides nothing about anything. In revisions, repeat the
invariants verbatim: a model re-reads the whole prompt each time, and anything dropped is renegotiated by default.

## 2. Frame shape

Aspect ratio is a composition decision, not an export setting. Brief each frame shape as its own shot: a composition
that sings in a wide frame collapses in a tall one, and the fix is recomposing, not cropping.

- **Wide (16:9 and beyond):** lateral staging, subject on a third with environment carrying the other two, horizon low
  or high, depth read left-to-right as well as front-to-back. Watch for dead corners.
- **Square-ish (1:1, 4:5):** diagonal staging earns its keep; stack depth vertically — foreground low, subject mid,
  background band high. Centred subjects are hardest to justify here.
- **Tall (9:16, 2:3):** vertical stack — foreground at the bottom edge, subject in the middle band, sky, ceiling, or
  copy zone above. Subject scale shrinks fast; decide whether the figure or the place is the subject.
- **Panoramic:** one horizontal band of action, strong foreground anchor at one end, diminishing repeats toward the
  other.

State the shape as the model's parameter or brief field where one exists. Inside the prompt body, describe what survives
that shape — the crop, the subject's scale as a fraction of frame height, where the negative space sits — rather than
relying on ratio words the model may ignore when a parameter already governs it. Where type is planned, reserve its band
now (top third, bottom band, a clean wall) and compose the subject around it; see `text-in-image.md`.

## 3. Subject — casting, placement, scale, orientation

### Casting tear sheet

A person is specified like a casting decision, not a vibe. Six fields, each observable:

- **Age band** — a range or life stage ("late fifties"), not "old" or "young".
- **Physicality** — build, posture, how they carry weight.
- **Hair and skin** — cut, length, texture, tone, weathering; the details a default face erases.
- **Expression and gaze** — face as mechanics (below), gaze on a named target.
- **One history cue** — the single detail that implies a life: a mended cuff, a sunburnt neck, ink under the
  fingernails. One, chosen; three becomes costume.
- **Wardrobe by name** — garment plus cut, fabric, and condition: "a boxy double-breasted wool coat, frayed at the
  cuffs", not "stylish outfit". State "no visible logos" as a positive fact where it matters.

The set gets the same treatment: material plus wear plus story objects — "scuffed formica counter, a chipped enamel mug,
a wall calendar two months out of date" — never "a cosy café interior".

### Placement

Name one:
- On a thirds intersection — say which ("upper-left intersection").
- Along a third line — "her body runs down the right vertical third".
- Low third — subject in the bottom band under a large sky, ceiling, or wall.
- Edge placement — subject 10–15% in from one edge, facing into the frame.
- Corner anchor — subject small in a corner, the rest negative space or environment.
- Framed centre — centred inside a frame-within-a-frame (doorway, arch, window). The enclosure makes the centre earn its
  place.
- Centred symmetry — only when symmetry is the meaning (confrontation, ritual, a monument, a poster hero). One element
  must break it: a tilted head, light on one side, an object off-axis.

**Scale:** state the subject's share of the frame, as a fraction of frame height. "Fills the left third from crown to
mid-thigh" · "head and shoulders fill two-thirds of the frame" · "a figure under a tenth of the frame height". Scale is
the fastest way to change what an image says: large = intimacy and pressure; small = isolation, scale, story in the
environment.

**Lead room:** the empty side of the frame sits where the subject looks or moves. Reversing it (subject at the edge they
face) creates tension — use only on purpose. **Horizon:** upper or lower third, never bisecting the frame, never through
a head or neck; tilted only as a Dutch angle with a reason. **Balance:** asymmetric weight — subject on one side, a
secondary mass on the other (a light source, a dark doorway, a second figure, a large foreground blur).

### Orientation, pose, acting

- **Body vs head vs eyes** are three separate decisions. Shoulders three-quarter to camera, head turned toward the
  window, eyes lowered to the cup in her hand.
- **Gaze target** is a thing: "eyes on the cracked phone screen", "looking past the lens toward the doorway at frame
  right". Into the lens only as chosen confrontation.
- **Weight:** which leg carries it, whether the hips counter the shoulders, what the body leans on. A body with no
  weight distribution floats.
- **Mid-action:** a pose is one frozen instant of an action. Write the action — "halfway through pulling off her glove
  with her teeth" — not "standing in the snow".
- **Hands:** each visible hand does something specific — gripping, pressing, hovering, half-open. Idle hands default to
  stock poses.
- **Face as mechanics:** inner brows raised and pinched · lower lids tensed · gaze unfocused · lips pressed thin · jaw
  shifted to one side · nostrils flared · a swallow caught mid-throat. Never an emotion label alone. See
  `vocabulary.md`.

### Edges, crops, tangents

- **Crop between joints:** mid-thigh, mid-forearm, mid-upper-arm, mid-shin. Never at the neck, wrist, elbow, knee, or
  ankle — those crops amputate.
- **Tight portraits crop the skull, not the chin:** cutting the top of the head reads intentional and intimate; empty
  headroom reads amateur.
- **Tangents to kill:** horizon touching the head · outline touching the frame edge · fingertip ending exactly at the
  edge · a pole or roofline growing out of the head · two shapes' edges kissing. Overlap clearly or separate clearly.
- **Open composition:** let something enter or bleed off a frame edge — a branch, a shoulder, a car bumper. The frame
  becomes a slice of a larger world; everything sitting neatly inside reads as stock.

## 4. The depth stack

Every image has three planes with specific content, plus at least one overlap between them.

- **Foreground (FG):** a named object native to the scene · its position (which edge or corner, how much of the frame) ·
  its state: out-of-focus blur, dark silhouette, sharp macro texture, or semi-transparent (glass, rain, smoke, sheer
  fabric). Its job: frame the subject, point toward it, or set the viewer's distance — hidden observer vs participant.
- **Midground (MG):** the subject, plus its contact with the world — feet on a surface, a hand on an object, a cast
  shadow on the ground. Contact prevents floating.
- **Background (BG):** specific content ("a row of shuttered shops, one vending machine still lit") plus a treatment:
  blur amount, atmospheric fade, simplified painting, a value band darker or lighter than the subject.

**Extreme close-ups:** the face is the stack. FG is the nearest plane — nose tip and near cheek falling slightly soft,
or a hand, hair strands, a collar crossing the face. The focal plane is the eyes. BG is whatever sits behind the head.
**Wide and extreme-wide shots:** the stack is the landscape. FG anchor (rocks, grass, a railing) · MG subject, often
small · BG range in atmospheric fade.

**Name at least three depth mechanisms.** Never write the word "depth" — write the mechanisms:

| Mechanism | What to write | Styles |
|---|---|---|
| Overlap / occlusion | what covers what | all |
| Scale diminution | near objects large, the same objects small far away | all |
| Atmospheric perspective | distance lighter, cooler, lower contrast, less saturated | all except flat graphic |
| Focus falloff | what is sharp, what softens, how fast | photo, 3D, painterly ("background painted soft, no linework") |
| Linear perspective | converging lines toward a named vanishing point | all |
| Value separation | planes in distinct value bands (dark FG, mid BG, bright subject) | all |
| Temperature separation | warm near, cool far — or the reverse | all |
| Light pools | alternating lit and shadowed bands receding | photo, painterly, 3D |
| Detail gradient | crisp texture near, simplified shapes far | all, essential in 2D |
| Height in frame | farther objects sit higher in the frame | all |
| Cast shadows across planes | a FG object's shadow falling onto the MG floor | photo, painterly, 3D, cel |
| Frame within a frame | doorway, arch, window enclosing the subject | all |
| Reflections | puddles, glass, polished floors doubling the space | photo, painterly, 3D |
| Particles at depth | rain, dust, snow, fog lit at different distances | photo, painterly, 3D, cel |
| Texture gradient | floor tiles, grass, or waves compressing toward the horizon | all |
| Edge control | hard edges at the focal point, lost edges at periphery and distance | painterly, cel, photo |
| Line weight by depth | heavier outer contour near, thinner or no line far | cel, comic, ink, illustration |

## 5. Foreground library and occlusion

Pick something the place would really contain. Never a random blur.

- **Street / vehicle:** rain-beaded glass · chain-link fence · a passing stranger's shoulder · bus-stop pole · steam
  from a grate · hanging power lines · scooter mirror · windshield wiper streak · dashboard glow
- **Home / café / office:** door-frame edge · lampshade · cup rim · curtain edge · chair back · stacked books ·
  houseplant leaves · bottle necks · condensation on glass · another diner's hand · desk edge · blinds · monitor edge
- **Nature / sport:** grass blades · fern fronds · low branch · lichen-covered rock · reeds · snow-loaded bough · net
  mesh · crowd silhouettes · a rail · a ball near the lens · an opponent's arm
- **Industrial / historical / fantasy:** scaffolding pipe · hanging chain · rebar ends · forklift tine · pallet stacks ·
  torch bracket · banner edge · stone arch · weapon hilt · cart wheel · lantern glass
- **Studio and product:** an out-of-focus prop · the plinth edge · a second product · a fabric fold · a scattered
  ingredient

**Occlusion** — at least one overlap per image, stated in the prompt: FG over subject ("the out-of-focus fence wire
crosses the lower edge of his coat") · subject over BG ("her head overlaps the lit window behind her" — also a
separation device) · figure over figure (the near shoulder covers part of the far figure) · self-occlusion (an arm
across the torso, a hand partly over the mouth, the nose bridge hiding the far eye's inner corner) · environment over
environment (layered buildings, stacked ridges) · type and image (the head in front of the headline, or the headline in
front of the torso). Rules: overlaps are partial, the occluded thing stays readable; never hide the focal point unless
hiding it is the idea; a near-miss is a tangent.

## 6. Camera — position and consequence

State all five position decisions:

1. **Shot size:** extreme wide (figure lost in place) · wide · full (head to feet) · medium-full / cowboy (head to
   mid-thigh) · medium (waist up) · medium close-up (chest up) · close-up (head and shoulders) · extreme close-up (part
   of the face) · insert / macro (an object detail).
2. **Camera height** — concrete, never "low angle" alone: lens a few centimetres off the floor · ankle height · knee
   height · waist height · chest height · standing eye level · just above head height · from a second-floor window ·
   overhead, lens pointing straight down · aerial.
3. **Vertical tilt:** tilted up (monumental, the subject towers) · level · tilted down (exposure, vulnerability,
   overview). Height and tilt are separate decisions: a knee-height camera tilted up and a knee-height camera kept level
   are different images.
4. **Horizontal angle:** frontal · three-quarter front · profile · three-quarter back · from behind · over a shoulder.
5. **Distance and perspective:** photographic — focal length (24 / 28 / 35 / 50 / 85 / 135 / 200mm) and aperture
   register; stylized — "wide-angle perspective with exaggerated near-far scale", "telephoto-flattened stacked planes",
   vanishing point placement ("low vanishing point near the bottom edge", "three-point perspective looking up").

**Rule:** eye level, frontal, normal lens, and medium shot are the stock-photo signature. Use at most one of the four
per image, and only on purpose. Gimmicky extreme angles are the equal and opposite failure — an angle must serve the
moment, not announce itself.

**Camera consequence:** every capture number must change a visible result, or it is cut. Capture system or film stock,
focal length, aperture, shutter, ISO — keep each only where it predicts focus falloff, motion blur, grain or noise,
perspective compression, highlight behaviour. "85mm, f/2, the far eye already soft" is a decision. A string of settings
with no visible consequence is decoration. The boundary test for camera and film-stock shorthand: allowed when it
predicts a visible consequence and is paired with that consequence in the same breath; banned when it is prestige
vocabulary with no visible decision attached. See `banned-vocabulary.md` for the vocabulary side of that line; this file
owns the composition side.

**Physical agreement:** wide lenses pair with close distance, deep focus, and stretched near objects; telephoto pairs
with distance, compression, and shallow focus. A 24mm with razor-thin bokeh, or a 200mm with exaggerated near-far scale,
reads as generated.

## 7. Light — a diagram, not an adjective

"Moody lighting" decides nothing. Specify the diagram:

- **Source** — window, bare bulb, overcast sky, neon sign, fire, phone screen.
- **Position** — camera-left, behind the subject, low from the floor, overhead.
- **Hardness** — hard-edged shadows from a small source, or soft wrap from a large one.
- **Fill and ratio** — how much the shadow side is lifted: none (shadows go black), weak bounce off a wall, strong fill
  that nearly matches the key.
- **Temperature** — warm practical against cool daylight, and which one wins on skin.
- **Shadow consequence** — where shadows fall and what they do: raking across the floor toward camera, pooling under the
  subject, striping through blinds.

A named setup alone ("Rembrandt lighting", "three-point lighting") does not count — if used, it is immediately cashed
out in source, position, and consequence. Light is motivated: every bright area traces to something in or just outside
the scene, and the brightest value in the frame belongs to the focal point (section 8).

## 8. Palette roles, value structure, eye path

Colour is cast in roles, not listed as a mood:

- **Dominant** — the colour family that owns most of the frame (the set, the sky, the coat).
- **Secondary** — the supporting family, usually the counter-temperature.
- **Rationed accent** — one saturated note, small and placed: a red scarf, a lit sign, a single yellow door. Rationed
  means it appears once, at or near the focal point.
- **Forbidden colours** — named exclusions where the default would wander ("no teal, no orange" against the stock
  grade).

Bind hex values to specific objects only where the model actually honours them; see `model-dialects.md` and
`json-prompting.md`. Elsewhere, name the colour on its object ("oxide-red door"), never as a floating palette list.

**Value structure:** three or four value groups, named — "dark foreground frame, mid-tone street, the face the brightest
plane". The strongest contrast sits at the focal point; if the brightest thing is a background window, the subject
loses. **Separation:** the subject's silhouette reads against its background — light on dark, dark on light, a rim, or a
temperature break. Subject and background sharing a value flattens the image. **Eye path:** entry (usually a corner or
edge) → a lead line (rail, beam, gaze, road) → the focal point → a secondary point that rewards a second look. One clear
path; two competing paths read as clutter.

## 9. Anti-default specification

Wherever the prompt is silent, the model returns its statistical average:

- subject dead centre, filling about 60% of the frame height
- camera at standing eye level, perfectly level, normal-lens medium shot
- face square to the lens, eyes into the lens, stock pose, idle hands
- soft, even, frontal light with no source and no shadow consequence
- nothing in the foreground; a generic blurred or seamless background whose logic dissolves on inspection
- horizon through the middle of the frame
- poreless, symmetric skin; every colour at the same saturation; every surface clean, tidy, and new; everything
  hyper-sharp at every distance

Silence equals default. Name the specific default this image is most at risk of — centred subject, sourceless light,
tidy set, dissolving background — and specify against it with observable decisions, not negations alone: not "not
centred" but "subject on the left third, head cropped by the top edge"; not "no blur" but "the shuttered shops behind
her stay readable, one vending machine lit".

**Thumbnail tell-check:** shrink the image mentally to thumbnail size. Subject, action, and light direction must read
instantly. If any of the three dissolves, recompose — bigger subject, clearer silhouette, stronger value separation —
before adding detail. Detail cannot rescue a composition that fails small.

**Legibility vs candid imperfection:** imperfection is welcome in texture, light, focus, and capture accidents — grain,
a blown highlight, a slightly missed focus, a tilted horizon with energy. It never lives where it obscures the subject
read. The documentary register is built deliberately: a named capture system, its grain, halation, and focus behaviour,
available light only, one exposure flaw, observational framing that feels found rather than staged. Rotate capture
systems across a series so one stock does not harden into a house default.

## 10. Idea and moment

Composition serves an idea; a well-composed stock trope is still slop. Build the concept before the shot:

- **Tension pair** — two forces in one frame: order vs decay, small figure vs vast machine, celebration vs exhaustion.
  The composition stages the tension spatially.
- **Emotional core** — the feeling in one plain word, used to arbitrate decisions: when two placements both work, the
  one that serves the core wins.
- **Boundary list** — what this image refuses: no stock tropes, no cliché props, no default setting. Written before
  generating, checked after.
- **References, direct and indirect.** Direct: how the real thing looks and behaves. Indirect: an unrelated domain's
  shape, material, or structure borrowed as form — a building massed like a beached ship, a dress structured like folded
  paper. Indirect references are where originality usually enters. A style reference, per the law above, contributes
  technique only, never subject or composition.
- **Triangulation and collision:** hold the concept against two or three unlike reference points, or collide two ideas
  that do not belong together, and keep the friction. A concept that survives only one reference is probably that
  reference.
- **Moment verb:** the action has a before and an after the viewer can infer — "catching", "hiding", "repairing",
  "waiting out". A static pose in a pretty place is a diorama, not a moment. Every scene needs a real moment with
  tension in it.

**Novelty law:** standalone work brings genuinely new ideas each round — no recycled scenes, poses, or settings. Within
a series, the locked invariants (identity, style, world rules) hold firm and novelty lives in moment and composition,
never in identity or style drift.

## 11. Spatial language

Models read relationships better than coordinates. Give position redundantly — **zone + relationship + scale +
occlusion** in one clause: "left foreground, large, cropped by the frame edge, in front of the subject" beats any
coordinate pair on a non-layout model. The same redundancy applies everywhere: subject scale as a fraction of frame
height, distances in body lengths or metres, heights against known objects ("the sign hangs at twice her height").
Reserve headline and copy zones as named bands where type is planned ("the top quarter stays dark and empty for the
headline"; see `text-in-image.md`), and state what must not enter them. Where a model genuinely supports layout control,
use its mechanism per `model-dialects.md` — and still write the relationships, because layout boxes place things without
explaining them.

## 12. Recipes by shot type

Starting configurations. Adapt every field to the intent; never paste a recipe whole. Base plus alternates so a batch
can vary.

**Close-up portrait.** Base: 85mm, f/2, camera just below eye level tilted slightly up, head turned 25° off the lens,
eyes on something out of frame, face on the left third, skull cropped. FG: blurred shoulder or hair strand crossing the
lower corner. BG: practical lights two metres back as soft shapes. Key from the side the face turns toward. Alt: 135mm
profile, eyes closed, rim light only; or 50mm at chest height, head down, eyes up through the brows, hand crossing the
mouth.

**Environmental portrait.** Base: 35mm, f/4, waist height, subject on a third at 30–40% of frame height, leading line
toward them, FG object from their workspace in the near corner. Alt: 28mm at ground level, subject small at the top
third, floor as texture gradient; or from a doorway, subject deep in the room, lit by a window.

**Full-body / fashion.** Base: hip height, three-quarter angle, subject on the right third, weight on one leg,
mid-stride, feet and cast shadow visible, a little floor beneath. FG: architectural edge on the left fifth. Alt: knee
height tilted up against sky or ceiling; or high angle from a stairwell, floor pattern as background.

**Action or sport.** Base: ground-to-knee height, tilted up, 24–35mm, action on a diagonal, a limb or ball thrust toward
the lens, motion blur on extremities only, face frozen. FG: opponent's arm or net mesh, blurred. Alt: telephoto from the
stands, compressed crowd, panning blur; or overhead, court lines as geometry.

**Two-person scene.** Base: over-the-shoulder — near figure's shoulder and head-back occupy the left third, out of
focus; far figure sharp on the right third, facing them three-quarter; eyelines connect. Alt: near-far diagonal; or both
in profile, centred symmetry for a confrontation — then light only one face. **Group:** wedge or triangle staging,
varied head heights, overlapping bodies, one figure turned away, focus on one face. Never a line-up.

**Product or still life.** Base: three-quarter hero angle just above the surface, product on a third, raking light
skimming texture, contact shadow under the base, one FG prop blurred in a near corner, BG surface with its own texture
and light gradient. Alt: top-down flat-lay, deliberate negative space, one element off the edge; or lens at surface
level, product looming, surface receding as texture gradient.

**Landscape / interior / poster / macro.** Landscape: FG anchor low in sharp texture, MG subject on a third, BG ranges
in three atmospheric steps, horizon on a third, a scale object. Interior: through a doorway into a second room,
practicals at different depths, light pool between planes. Poster: type block as structure, figure overlapping it in
z-depth, falloff keeping the type area clean (see `text-in-image.md`). Macro: lens nearly touching the surface, thin
focal plane across one feature, raking light revealing texture.

**Multi-figure staging.** Never a line-up — figures side by side on one plane facing the lens is the multi-figure
default. Stage in depth: one near and one far, triangle or wedge, overlapping bodies, different head heights, eyelines
connecting figures to each other. One figure owns the focus — sharper, brighter, larger, or lit while the others fall
off. Name each figure's position, scale, orientation, and action; an unnamed second figure becomes a duplicate of the
first. Fewer figures render better; on a model still being calibrated for a style, keep to one or two.

**Style notes.** Photographic: depth of field, lens compression, atmosphere, light pools, reflections. Cel, anime,
comic, ink: FG as flat dark silhouettes or soft unlined colour, BG softer with thinner or no linework, heavier near
contour, temperature separation, rim light as a clean band. Painterly: lost-and-found edges, value grouping, thick paint
near, thin glazes far. Flat graphic: overlap, scale, stepped value bands, no blur. 3D stylized: depth of field, ambient
occlusion in contact areas, distance fog. No style is exempt from the depth stack or from legibility.

## 13. Pipeline awareness

Composition is decided in the prompt; it is not the whole pipeline. Exploration batch, reroll-vs-edit decision, local
repair, and upscale or detail pass are later stages with their own checks — do not ask one prompt to do every stage. A
prompt that tries to be final-detail-perfect usually spends its budget on texture and starves the composition, which is
the one thing later stages cannot fix. Get the shot right first; repair hands, text, and edges locally; upscale last.
See `quality-gate.md` for the stage checks.

## 14. Worked composition briefs

**Weak:** "A woman in a café, warm light, cosy atmosphere, detailed." **Decided:** "Editorial portrait, tall frame. A
woman in her late sixties, silver hair in a tight braid, ink-stained fingers, halfway through repairing a torn book
spine with a bone folder, eyes down on the work. She sits on the right third at two-thirds of frame height, shoulders
three-quarter to camera. Camera at table height, 50mm, level. Foreground left: the blurred rim of a teacup and a stack
of damaged books, cropped by the frame edge. Behind her, shuttered café windows in a darker value band, one hanging bulb
lit. Key light: hard late sun through the window at camera-right, raking across the table, shadow side lifted only by
weak bounce off the tabletop. Palette: dominant browns and dull green, rationed accent of red thread on the book spine,
no teal. No visible logos."

**Weak:** "A lighthouse at sunset, dramatic sky, epic." **Decided:** "Wide frame. A lighthouse keeper in oilskins
hauling the lamp-room door shut against the wind, small — under a tenth of frame height — on the lower-right third.
Camera at ankle height on wet rock, tilted up, 28mm, deep focus. Foreground: a rain-beaded railing crossing the
lower-left corner, out of focus. Midground: the tower's base and a path of light pools from two caged bulbs. Background:
sea and headland in two atmospheric value steps, horizon on the upper third. Light: cold overcast dusk as the dominant,
the lamp room's warm spill the rationed accent and the brightest value. Palette: slate and sea-green dominant, warm
amber accent only in the doorway, no orange sunset grade."

**Weak:** "A sneaker product shot, dynamic, studio lighting." **Decided:** "Square frame, product hero for a listing.
One scuffed trail shoe on the left third, three-quarter angle, lens at surface level, 35mm, the toe looming large and
cropped by nothing. It rests on wet slate; contact shadow under the sole, a shallow puddle reflecting the upper.
Foreground right: out-of-focus fern fronds. Background: a dark rock face falling off to black, top quarter kept clean
and dark for a headline. Light: one hard source high camera-left, raking across the mesh so the texture reads, no fill —
the shadow side falls to near-black. Palette: dominant charcoal and moss, rationed accent of the shoe's acid-yellow
laces, no visible logos."

## 15. The anti-flat check

Answer each with a pointable fact before delivery:
1. What is the deliverable, the one-glance message, and the frame shape?
2. Where is the camera — height, tilt, angle, lens — and what visible consequence does each capture number buy?
3. Where does the subject sit, and what fraction of the frame height does it fill?
4. What is in the foreground, where, in what state, doing what job?
5. What overlaps what? Which three mechanisms build the space?
6. What is the lighting diagram — source, position, hardness, fill, temperature, shadow consequence?
7. What are the palette roles, and where does the rationed accent sit?
8. Which default was specified against, and does the thumbnail still read?
9. What is the moment verb, and what breaks a frame edge — or why is the empty space empty?

Any vague answer means the prompt isn't finished.
