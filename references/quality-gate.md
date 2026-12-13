# Quality Gate — How to Judge, Fail, and Fix

The gate is binary: every applicable check passes, or the work goes back for repair. A check without a fix move
is incomplete, so each check below states what passing looks like, what failing looks like, and the repair.
Judge the final prompt text, the output image, and the pipeline stage — not the intention behind them. A
decision that stayed in your head does not exist for the model.

## Gate doctrine

- **Three objects of judgment.** (1) The prompt: are the decisions present, coherent, and in the target model's
  dialect? (2) The output: does the frame itself pass the thumbnail tell-check (§3) and the anti-slop tells? A
  well-written prompt that rendered generic still fails. (3) The pipeline stage: was this the right move —
  explore, reroll, edit, repair, upscale, composite — for the failure in front of you?
- **Legibility outranks everything.** Check 19 beats novelty (check 20), beats the anti-stock-default rule
  (check 3), and beats cleverness. A legible stock choice always beats a confusing novel one.
- **Style reference = style only.** Technique may transfer; subject matter never does. Check 17 is the subject-
  leakage fence and it has no exceptions.
- **Conditional checks (21–26) are not optional.** Mark one N/A only when its condition is genuinely absent (no
  reference, no series, no text, no structured mode), and be able to say why. Silence is not N/A.
- **Classify before retrying.** A failed output gets a failure class (§5) before any new generation. Retrying
  without a class is gambling, not directing.

## 1. The numbered checks

Checks 1–20 are the core gate. Checks 21–26 are conditional audits that join the gate whenever their condition
is present.

### Subject

**1. The moment is nameable.** Pass: reading only the prompt, someone can say what is happening, to whom, and at
what instant. Fail: a list of attributes with no event ("a woman, rainy city, neon"). Fix: choose the instant —
mid-action, just-after, about-to — and rewrite around it.

**2. Subject has identity and a moment.** Pass: ≥2 identifying details; people get a mid-action verb with weight
or contact, a face as muscle facts (brows, eyes, mouth, jaw), and hands doing something; objects and places get
a state in time. Fail: "a young woman standing", "sad expression", hands unmentioned in a half-body shot. Fix:
add the identifying mark, the weighted verb, the physical face, and a job for each visible hand.

### Composition

**3. Camera is fully stated.** Pass: shot size, a height you could set a tripod to, tilt, horizontal angle, and
lens or stylized perspective; at most one stock default (eye level, frontal, normal lens, medium shot), and only
on purpose. Fail: "low angle shot", or any of the five missing. Fix: state all five concretely; change at least
three of the four stock defaults — unless legibility (check 19) needs the stock choice, in which case keep it
and say so.

**4. Placement is named and scaled.** Pass: a named position (third, edge, corner), the subject's share of the
frame, and lead room on the side the subject faces or moves toward; centered only when symmetry is the meaning,
with one element breaking it. Fail: "subject on the left" with no scale; centered with no reason. Fix: name the
third and the frame share; justify or break the symmetry.

**5. Orientation points somewhere.** Pass: body angle, head turn, chin, and a gaze target that is a thing in or
out of frame (objects: which face turns to the lens, which way the form points). Fail: "looking away" — at what?
Fix: name the target; gaze into the lens only as a chosen confrontation.

**6. Foreground exists and has a state.** Pass: object + where in frame + state ("rain-beaded glass across the
lower-left third, out of focus"). Fail: "foreground elements", "blurred foreground". Fix: pick an object native
to the scene, place it, give it focus or value state. Extreme close-ups: the nearest plane (nose tip, hair,
fabric crossing the face) is the foreground.

**7. Something occludes something.** Pass: a sentence where one plane covers part of another. Fail: planes
listed but never overlapping — the cardboard-cutout look. Fix: write the overlap explicitly; type over figure or
figure over type counts in poster work.

**8. Depth stack is specific, mechanisms named.** Pass: foreground, midground (with the subject's contact with
the world), and background each hold specific content with a treatment; ≥3 depth mechanisms named (overlap,
scale drop, atmospheric fade, focus falloff, value banding, lead line). Fail: "background: city lights"; "adds
depth". Fix: give each plane a noun and a treatment; name the mechanisms, don't assert the effect.

**9. Edges are deliberate.** Pass: crop lines fall between joints; no tangents; something bleeds off an edge or
the empty space is stated negative space; horizon never through a head or neck. Fail: feet cropped at the ankle;
empty headroom over a close-up. Fix: move the crop to mid-limb; spend the empty space or claim it as negative
space with a job.

### Light, color, surface

**10. Light is motivated and diagrammed.** Pass: a source you could buy or point to, direction, hard or soft,
temperature, fill and its temperature, a separation device (rim, value, or temperature contrast), shadow
behavior, and the brightest value on the focal point. Fail: "soft lighting", "dramatic light", no separation in
a dark scene. Fix: name the practical source and draw the diagram in words; move the brightest value onto the
subject.

**11. Palette has roles.** Pass: three to five named colors with roles (dominant, secondary, accent), saturation
discipline, grade or palette logic stated. Fail: "warm tones", "vibrant palette". Fix: name the colors, assign
the roles, cap the accent.

**12. Materials wear; imperfections exist.** Pass: ≥3 materials with their wear, ≥2 imperfections across subject
and environment; skin specified zone by zone on close work. Fail: "detailed textures"; skin unspecified on a
close-up. Fix: name the material, its wear state, and the flaw that makes it real.

### Language and physics

**13. Banned vocabulary is purged.** Pass: clean scan of all eight categories in `banned-vocabulary.md`
(exclusion clauses exempt). Technical shorthand survives only under the boundary test: it must be paired with
its visible consequence in the same breath ("Rembrandt lighting — a small lit triangle on the shadow cheek").
Fail: any hit, including "conveys", "a sense of", an artist or platform name, or shorthand standing alone as a
wish. Fix: decode vibe words into decisions, delete prestige words, rebuild names as technique, pair or cut
shorthand.

**14. Physics agree.** Pass: lens, distance, and blur agree; shadows fall away from the named source; bodies
have weight and contact; a stylized medium holds no stray photo or render terms. Fail: "24mm, extreme bokeh";
key from the left with shadows on the left; "cel shading, pore-level skin". Fix: reconcile the contradiction at
its source — change the lens, the light, or the medium term, not all three vaguely.

### Delivery

**15. Dialect, band, and text rules hold.** Pass: word count inside the target model's band (`model-
dialects.md`), dialect syntax right, compression removed words and never decisions, no ratio or frame-shape
words in prose, text rules from `text-in-image.md` applied when text appears. Fail: a thin prompt on a prose
model; "vertical poster" in prose. Fix: re-expand to decision density or re-compress by the dialect's
compression order; move ratio to a parameter only when the user supplied one.

**16. Default-render test is blocked.** Pass: the three most generic outcomes the model would produce from this
draft are named, and each is contradicted by a specific clause (§4). Fail: test skipped, or a generic outcome
with no blocking clause. Fix: imagine the average render, name its three defaults, add the clause that kills
each.

**17. Style decontamination — zero subject leakage.** Pass: nothing of the reference's subject matter survives —
no shared hair-plus-color, face, outfit, prop, setting, pose, or layout; only technique transferred (line,
shading, proportion system, palette logic, texture, edge handling). Fail: the new character wears the
reference's jacket; the new scene re-stages the reference's room. Fix: rebuild the subject from scratch — new
hair, face, wardrobe, setting, composition — and re-audit element by element against the reference.

**18. No drift.** Pass: length and decision count at least equal to the first prompt delivered for this model in
the conversation; batch prompts compositionally distinct (no two share camera height, placement, and shot size);
no prompt leaning on another ("same lighting as before"). Fail: prompt six is half of prompt one; three batch
prompts all medium shots at eye level. Fix: fresh blueprint, full density, varied composition axes.

**19. Legibility — the one-glance test.** Pass: at thumbnail size, subject, action, and light direction read
instantly (§3); the frame feels like a place the viewer is standing — off-center subject, negative space doing
work, a foreground to look past, stacked depth, one clear visual path, a hint of what lies outside the crop.
Fail: framing so extreme, tight, or clever the subject is unrecognizable; novelty that costs recognition; a
gimmick angle substituting for a viewpoint. Fix: pull back, simplify the angle, restore the visual path — keep
the strongest legible decision and drop the weirdest one. This check outranks 3 and 20.

**20. Idea novelty — a real moment, freshly earned.** Pass: subject, scene, and archetype are genuinely new for
this round — not reused from earlier in the conversation, not the same idea relit; the scene holds a moment with
tension, an event or a question with teeth; open briefs reach across domains — different worlds, people, things.
Within a series, invariants lock (check 23) and novelty lives in moment and composition instead. Fail: stock
tropes (the lone astronaut, the sad robot in a scrapyard, the viewport stare) — static dioramas of a person
looking at a thing; recycled scenes in new lighting. Fix: change the event, not the wardrobe; if the idea
survives a costume swap unchanged, it was never an idea.

### Conditional audits

**21. Decision completeness and dilution.** (Always applies; see §2.) Pass: every important visual decision is
explicit and no clause is dead weight. Fail: undecided slots the model fills with defaults; synonyms, prestige
words, or numbers that change nothing; fields contradicting each other. Fix: decide the slot or cut the words;
resolve the collision in favor of the moment.

**22. Reference audit.** (Applies whenever any reference image is used.) Pass: every reference has a named job,
a scope, stated invariants, and a do-not-copy fence; style references contribute technique only (check 17);
identity references are used only for user-supplied characters or products; outputs pass a bleed check against
each reference. Fail: a reference attached "for vibe"; identity drifting toward a style sample's face. Fix: name
the job and fence, or detach the reference.

**23. Series and character consistency.** (Applies to repeatable subjects and sets.) Pass: the identity block is
verbatim across prompts, reference roles are named, wardrobe state is versioned, panels are functional, and no
panel is chained from the previous panel's output (`character-workflow.md`). Fail: identity rephrased each time;
wardrobe silently changing; panel-to-panel chaining compounding drift. Fix: restore the verbatim block, re-
anchor to the identity reference, version the change explicitly.

**24. Text exactness.** (Applies whenever legible text appears; see `text-in-image.md`.) Pass: copy is within
the clean-plate threshold, each string is its own element with hierarchy, placement, and occurrence count, and
type has reserved space. Fail: dense copy asked of the model; strings buried in a style field; no fence against
extra text. Fix: cut copy, separate the strings, or generate a clean plate and set type outside.

**25. Structured-prompt audit.** (Applies in JSON or structured mode; see `json-prompting.md`.) Pass: schema
shallow, values narrative rather than keyword soup, counts declared in the array, the total, and a constraint,
exact text inside text elements, no fake-precision fields, serialization matching the target model. Fail: deep
nesting, invented numeric fields the model cannot honor, counts stated once and contradicted by the array. Fix:
flatten, narrate the values, declare counts three ways, delete precision theater.

**26. Pipeline-stage fitness.** (Applies whenever an output exists or a next step is chosen.) Pass: the stage
matches the failure class — exploration for a new direction, reroll for composition/casting/environment failure,
edit or inpaint for local failure, upscale last, composite when exact truth is required (§5). Fail: inpainting a
broken composition; upscaling an unapproved frame; regenerating a logo that should composite. Fix: reclassify
the failure and change stage, not adjectives.

## 2. Decision and dilution audit

Complexity is decision density within the target model's band — not length. A long prompt of synonyms is thin; a
short prompt where every clause decides something is dense.

**Decision audit.** Each of these is decided explicitly or consciously waived: deliverable · subject ·
action/moment · placement and scale · depth stack · foreground and occlusion · camera height, angle, and focal
consequence · light diagram · palette roles · materials and wear · texture and imperfection · text hierarchy
where present · exclusions. Any undecided slot is a default the model will choose for you — that is check 16
failing in slow motion.

**Dilution counter-check.** Cut or repair: synonyms restating one decision · prestige words that change nothing
in the frame · numbers with no visible consequence · clauses contradicting each other (field collision: a tense,
frightened moment lit by warm golden calm; a hard-noon sun with fog-soft shadows). When two fields collide, the
moment wins and the other field is rewritten to serve it.

## 3. Thumbnail tell-check

Shrink the output (or imagine the prompt's render) to thumbnail size. Subject, action, and light direction must
read instantly. If any of the three needs squinting, check 19 fails regardless of how good the full-size frame
looks — feeds, grids, and first glances all judge at thumbnail size.

**Anti-slop tells — any one present is a fail to repair, not a style:** poreless symmetric skin · sourceless
even light · centred default composition · tidy, unlived-in sets · hyper-sharp detail with no capture accidents
· background logic that dissolves on inspection · statistical-average perfection · generic beauty vocabulary in
the prompt · mood adjectives untied to observables. Each tell maps to a check: skin to 12, light to 10, centring
to 4, sets to 8 and 12, sharpness to 14, background to 8, perfection to 2 and 12, vocabulary to 13, mood to 1
and 2.

## 4. The default-render test

Picture the most average image the model could make from the draft — follow every stated clause, use defaults
wherever the draft is silent. Name the three most generic things in it. Each must already be blocked by a clause
in the prompt.

**Example draft:** "A boxer in a dim gym, sweat on his face, single overhead bulb, teal and amber palette,
gritty texture."
1. Centered, facing the lens, gloves in a stock guard. → Block: "seated on the ring apron, elbows on knees,
   gloves hanging between his feet, head dropped, eyes on the canvas", placed on the right third.
2. Eye-level medium shot, normal lens. → Block: "lens at ring-apron height, 35mm, three-quarter from his left,
   slightly tilted up".
3. Empty foreground, black-void background. → Block: "the bottom rope crosses the lower fifth out of focus,
   cutting across his shins; behind him a heavy bag still swinging, chain catching the bulb light, peeling
   posters on cinder block two meters back".

And "gritty texture" fails check 13 — decode it: "cracked red vinyl on the ring apron, tape frayed on his
wrists, a split scab above the left eyebrow".

## 5. Failure classification and retry rules

The pipeline, not the single prompt, is the unit of quality: exploration batch (10–20 frames for a new
direction) → hold/change critique → reroll or edit → local repair → upscale last → composite/type outside when
exact truth is required. Judge each stage; a good prompt pushed through the wrong stage still fails.

**Hold/change critique.** After any batch, name what to hold verbatim and what to change, one variable at a
time. Changing three things at once teaches nothing about which one worked. Seed discipline is experiment
control: fix the seed to compare variables fairly; a seed is not a character lock and not a style lock —
identity and style come from references and verbatim blocks (checks 22–23), never from a seed.

| Failure class | Signature | Correct move |
|---|---|---|
| Composition | Subject misplaced, flat, illegible at thumbnail | Reroll / recompose — never inpaint a broken frame |
| Casting / identity | Wrong person, drifting face, merged figures | Re-anchor: identity reference, verbatim block, fewer figures |
| Environment | Background logic dissolves, wrong place | Reroll with a specific stack, or replace the plate |
| Local defect | Hands, small artifacts, one wrong object | Edit / inpaint with a tight selection |
| Text | Garbled, duplicated, hierarchy collapsed | Clean plate + type outside, or a native-JSON text model |
| Style bleed | Reference subject matter leaking in | Tighten the fence (checks 17, 22); rebuild the subject |
| Dilution | Everything vaguely present, nothing decided | Cut words; raise decision density (§2) |
| Contradiction | Fields fighting (tense mood, golden calm) | Resolve the collision; the moment wins |

**Retry rules.** Reroll when composition, casting, or environment failed; edit when the failure is local. Local
repair uses the tightest selection that contains the defect. Upscale and detail come last, on an approved frame,
with their own tell-check — upscaling invents detail and can reintroduce every tell in §3. Composite or set type
outside the model whenever exact text, logo, or product truth is required; never regenerate what must be exact.
Two failed patch rounds → stop appending qualifiers and rewrite from the brief. Log which fields or clauses a
model ignores across seeds; a clause ignored three times is rewritten in the model's dialect or dropped, not
repeated louder.

**Drift alarms — stop and rebuild from a fresh blueprint when:** the prompt is >20% shorter than the first
delivered for this model · the Map has fewer than five entries · the prompt refers to another prompt · two batch
prompts share height, placement, and shot size · the draft got less effort because the request was short or
casual.

## 6. A worked repair

**Thin draft (fails 2, 3, 4, 6, 7, 8, 10, 11, 13):** "Cinematic portrait of a woman in a rainy city at night,
neon lights, moody atmosphere, highly detailed, bokeh."

**Repaired:** "Medium close-up of a woman in her late thirties sheltering under a shop awning at night, shaking
rain off a folded black umbrella with her right hand, her left hand pinching the collar of a wet charcoal wool
coat closed at her throat. Lens at chest height, 85mm at f/2, three-quarter from her right; she sits on the left
third, head and shoulders filling two-thirds of the frame height, cropped across mid-chest, face turned toward
the street at frame right, eyes narrowed on an approaching taxi's headlights beyond the edge, jaw set, a strand
of wet hair stuck across her cheekbone. Foreground: rain-streaked shop glass across the left fifth, out of
focus, overlapping the back of her shoulder. Behind her, three meters back, a closed noodle bar's red sign and a
green pharmacy cross dissolve into large soft discs, doubled in wet pavement. Key: the red sign from behind-
left, rimming ear and hair; fill: cool white from a vending machine off frame right — the face is the brightest
plane. Palette: wet charcoal, signal red, pharmacy green, cool skin highlights. Texture: wool beaded with water,
scuffed umbrella handle, mascara smudged under the left eye, fine pores, faint redness at the nostrils. No
plastic skin, no glow on the skin, no lens flare."

**Map:** Placement left third, two-thirds height · Camera chest height, 85mm, three-quarter right · Depth rain
glass → her → sign discs + reflections · Light red rim behind-left, cool fill right · Palette charcoal, red,
green.

## 7. Final-pass checklist

Run in order; any "no" sends the work back to the named check.

- [ ] Moment nameable, subject identified, hands placed (1–2)
- [ ] Camera five stated, placement scaled, gaze targeted (3–5)
- [ ] Foreground stated, occlusion written, stack specific, edges deliberate (6–9)
- [ ] Light diagrammed, palette roled, materials worn (10–12)
- [ ] Purge clean with shorthand paired, physics agreeing (13–14)
- [ ] Dialect and band right, defaults blocked, no leakage, no drift (15–18)
- [ ] Thumbnail reads: subject, action, light — instantly (19, §3)
- [ ] Idea fresh, moment tense, no stock trope (20)
- [ ] Decisions complete, no dilution or collision (21, §2)
- [ ] References fenced, series locked, text exact, structure sound (22–25, or N/A stated)
- [ ] Next stage matches the failure class; upscale last; exact truth composited (26, §5)
