# Reference Workflow — Every Reference Gets a Named Job

When the user supplies an image alongside (or instead of) a text brief. A
reference is raw material for decisions — never a vibe to channel, and never
content to clone. The governing law is in `style-dna.md` §1: a style reference
transfers rendering technique only. This file fences every other purpose so
that nothing crosses over by accident, habit, or model bleed.

## 1. Look at the image first

- Read the actual image. Never work from the user's description alone —
  descriptions drop the decisions that matter (exact palette behaviour, line
  weight, light quality, letterform volume, material finish).
- Note everything you see, then sort it before writing anything: technique
  fields on one side, subject matter on the other (`style-dna.md` §2, step 3).
- If several images arrive, look at all of them before assigning jobs; roles
  are relative, and the second image often exists to correct the first.

## 2. Reference purposes and fencing

Every reference gets exactly one primary purpose. The purpose decides what may
cross over; everything outside the fence is do-not-copy, even if it is
prominent in the image.

| Purpose | When | What carries over | Fence |
|---|---|---|---|
| **Style** (the default) | "This look", "this art style", "make it like this", or unstated | Technique only, via `style-dna.md` | No characters, faces, hair, clothing, poses, settings, objects, or composition |
| **Identity** | The user supplies *their own* character, themselves, or a person to keep consistent | That identity: face, distinguishing features, proportions | Only when the user supplies their own character/person to preserve; style, setting, and pose still come from the brief |
| **Product** | The user supplies *their own* product to depict faithfully | The product's form, materials, colours, markings | Only the user's own product; scene, hands, background, and lifestyle context are invented |
| **Composition** | The user explicitly asks to borrow layout/structure | Spatial structure only: placement, mass balance, depth stacking, negative space | Only when explicitly asked; never subject matter, identity, or style unless separately assigned |
| **Palette** | "These colours" | Colour roles and relationships | Not the objects the colours were attached to |
| **Lighting** | "Lit like this" | Light logic: direction, quality, shadow colour, contrast | Not the scene that was lit |
| **Pose** | The user explicitly says "use this pose" | Body mechanics of the pose | Not the person, clothing, or setting performing it |

Rules that hold across all purposes:

- **Unclear purpose = style reference, technique only.** That is the safe
  default. Never infer permission to copy content from enthusiasm, repetition,
  or the user uploading the same image twice.
- **Identity and product preservation require ownership.** They apply only
  when the user supplies their own character or product to preserve. A
  reference of someone else's character or product is a style reference at
  most, however it is phrased.
- **Composition and pose require explicit asking.** "Like this" does not
  assign them. When assigned, they borrow structure only — the subject
  filling that structure is invented.
- **One job per reference.** If an image is meant to give both style and
  palette, say so as two named channels with separate scopes; an image with
  an unnamed second job is how subject matter sneaks in.

## 3. Job assignment: anchor / mood / avoid, by channel

Label every reference on two axes before prompting:

- **Force:** *anchor* (match this closely — identity, product, locked style),
  *mood* (direction only — palette feel, lighting atmosphere, texture), or
  *avoid* (negative reference — "not this finish, not this framing").
- **Channel:** identity, product, style, composition, palette, or lighting.
  One channel per reference unless explicitly split (§2).

For each reference, state three things in writing, however briefly:

1. **Scope** — what to borrow, positively and narrowly: "borrow the grain and
   palette only", "identity anchor: face and hair, nothing else".
2. **Invariants** — what must stay true regardless: "keep the subject
   original", "product markings unchanged", "style string verbatim".
3. **Exclusions** — the do-not-copy list: the subject nouns, settings, and
   motifs that must not appear.

A reference without scope, invariants, and exclusions is a pile of vibes, and
the model will resolve the ambiguity by copying the most salient thing in the
image — usually the subject. For ideation, pair a **direct** reference (same
domain as the target) with an **indirect** one (unrelated-domain shape,
material, or light) to avoid derivative results; label the board by job,
never by feeling. An avoid reference is a real tool: one clear "not this"
often fences a style better than a paragraph of negatives.

## 4. Working range, ordering, and role naming

- **Working range: 3–6 references.** Fewer is fine for a single clear job.
  More references is not more control — past six, references start averaging
  into each other, channels blur, and bleed rises. If the user supplies more,
  assign jobs to the strongest few and demote the rest to mood or drop them,
  saying so.
- **Order matters: identity first,** then product, then style, then
  composition, palette, and lighting. Models weight early references more
  heavily for *who/what* and later ones for *how it looks*; putting a style
  reference first invites its subject to become the subject.
- **Name roles in prose on every multi-reference model,** even when the model
  also accepts role tags or slots: "Image 1: identity anchor — same person,
  new scene. Image 2: style only — linework, shading, palette logic; do not
  reproduce its character, setting, or composition. Image 3: lighting mood —
  direction and shadow colour only." Prose roles survive model quirks that
  silently drop metadata.
- **Never describe a style reference's content in the prompt text.** Naming
  its character, setting, or props to say "not these" still puts those nouns
  in front of the model, which will paint them. Describe the technique you
  want; keep exclusions structural ("original character, original setting")
  rather than a list of the reference's contents. The written do-not-copy
  list (§3) is for you and the user; the prompt gets the positive fence.
- **Per-model caps and mechanics** (reference counts, role-labelled slots,
  style-reference parameters, identity locks, strength/lean settings) live in
  `model-dialects.md` — check there before promising a reference count or a
  lock strength. State the lean in the brief: tight lock for identity and
  product anchors, technique-level transfer for style, loose for mood.

## 5. Extraction → swap workflow

The standard run for any style-bearing reference:

1. **Assign jobs** (§3): force, channel, scope, invariants, exclusions.
2. **Extract:** decode technique into fields — medium, line, shading model,
   texture/grain, palette with roles, proportion system, light logic, finish
   (`style-dna.md` §2–3). Two lists: borrow / never borrow.
3. **Write the style string** from the borrow list only; check it contains no
   subject nouns from the reference.
4. **Swap:** keep treatment fields fixed, replace subject and identity
   entirely — new character, new setting, new moment, composition built
   fresh. Identity/product anchors are the only channels exempt from the
   swap, and only within their fence.
5. **Declare the split** in one line before the prompt: "Taken: [fields].
   Invented: subject, character, setting, composition." With multiple
   references, declare per reference.
6. **Generate, then run the bleed check** (`style-dna.md` §6) before
   delivering. For a reusable style, the six-still test (`style-dna.md` §5)
   replaces single-image judgement.
7. **Anti-slop pass on the reference itself:** references carry defaults too.
   Take the useful decisions (line logic, palette logic) and leave the
   generic finish — plastic skin, stock lighting, decorative garnish. A
   faithful copy of a mediocre finish is still mediocre.

## 6. Failure modes and fixes

**Subject bleed.** Output resembles the reference's character, setting, or
scene. The decode failed, not the model. Fix in order: remove subject nouns
from the style string; narrow the scope statement ("grain and palette only");
move the style reference later in the order; strengthen the technique fields
so the look can stand without its original subject; push the invented subject
further from the reference's. See `style-dna.md` §6.

**Style drift across a series.** Each generation looks slightly less like the
last. Cause is almost always reworded style strings or re-decoded references.
Fix: lock the style string and invariants verbatim, reuse the same anchor
stills, and put novelty in moment and composition (`style-dna.md` §8). If
drift persists, the style was under-specified — return to the bible and add
the axis that is wandering, then re-lock.

**Pose persistence.** The output keeps striking the reference's pose although
pose was never assigned. Models treat a strong silhouette as identity. Fix:
name a deliberately different pose and camera height in the brief, state
"original pose, original framing" in the fence, and if it persists, crop or
choose a reference whose pose is unremarkable, or decode to text and drop the
image reference entirely — a written style string cannot leak a pose.

**Left/right confusion.** Asymmetric details (parting side, scar, logo,
handedness, product markings) flip between generations. Fix: state the side
in words relative to the subject ("scar on the subject's left cheek, viewer's
right"), keep identity/product anchors first in order, reduce competing
references, and verify the delivered image rather than assuming the lock
held. Mirroring in post is legitimate for composition, never for identity or
product markings.

**Reference averaging.** Output is a bland blend of all references, matching
none. Too many references, or several anchors on the same channel. Fix: cut
to 3–6, one anchor per channel, demote the rest to mood, and sharpen each
scope until the jobs no longer overlap.

**Moodboard literalism.** Objects from a mood reference appear as props.
Mood was read as content. Fix: relabel with channel and scope ("lighting mood
only"), extract the variable into words (direction, colour temperature,
contrast), and drop the image once the words carry it.

**Identity softening.** The preserved person drifts toward a generic face
across scenes. Fix: identity anchor first, tightest available lock, fewer
style references competing, invariants restated verbatim each generation, and
scene/lighting changes introduced one at a time so the variable that breaks
identity is identifiable.
