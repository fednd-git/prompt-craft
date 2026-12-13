# Text in Image — Generated Type vs. Clean Plate

For any image that must carry legible text: posters, covers, labels, signage, logos. AI text rendering fails silently
— it produces something that looks like text at a glance and dissolves on reading. The prompt must be built to survive
it, and the first decision is whether the model should render the type at all.

## 1. When generated type is legitimate — and the clean-plate threshold

Thinking-mode models have made headline and short-passage text a legitimate ask: a headline, a subhead, a short line
or two, rendered as part of the image. That is the ceiling, not the floor. What still fails everywhere, on every
current model:

- Small print and fine print of any kind.
- Dense legal, contractual, or instructional copy.
- Dense multilingual text, especially mixed scripts in one block.
- Long passages where every word must be exact (verse, manifestos, menus, schedules).
- Exact logos, wordmarks, and product labels (see §6).

**Clean-plate threshold:** past headline + short subhead, stop asking the model to be a typesetter. Generate the plate
clean — scene, light, and reserved negative space where type will sit — and set the type outside the model, where
kerning, spelling, and hierarchy are guaranteed. Say so plainly when a brief crosses the threshold; offer the clean-
plate route instead of promising legible dense copy. A poster with perfect type composited over a generated plate
beats a generated poster with almost-words every time.

Generated type is the right call when the lettering itself is part of the artwork — painted signage inside a scene,
dimensional letterforms interacting with the subject, a headline the figure overlaps — and the copy is short enough to
survive.

## 2. Layout direction order

Direct the layout before the scene. Assemble text work in this order, whatever the model's dialect:

1. **Deliverable.** What this is: poster, cover, label, sign. The deliverable sets the reading distance and therefore
   the hierarchy.
2. **Exact copy, quoted, with hierarchy.** Every string verbatim in quotes, ranked: headline, subhead, footer. Nothing
   paraphrased, nothing implied.
3. **Layout and safe zones.** Where each string sits, what area stays clear, margins from the edges, what the
   illustration must not enter.
4. **Scene.** The image, composed around the reserved type space — not under it.
5. **Type treatment.** Face character, weight, case, color, alignment, finish.
6. **Palette and finish.** Overall color roles and surface, type included.
7. **No-other-text fence.** An explicit close: no other text, letters, signage, labels, or watermarks anywhere in the
   image.

Reversing this order — scene first, text squeezed in last — is how type ends up crowded into a corner over busy
detail, which is where it garbles.

## 3. Per-string discipline

Each string is its own element, directed separately. Never bundle copy into one clause and never bury copy inside a
style field, where the model reads it as decoration.

- **Exact text separated from typography.** The quoted string is the copy; the words around it describe the type.
  `Headline text: "NIGHT MARKET"` then, separately, its treatment. Mixing the two ("a bold NIGHT MARKET style
  headline") invites the model to render the description too.
- **Hierarchy explicit.** Headline largest, subhead medium, footer small — stated as relative scale, not hoped for. If
  everything is "large", nothing is.
- **Occurrence count.** State "render exactly once" for each string. Duplication — the headline echoing in the
  background, the footer repeated as signage — is a default failure, and the count is the fence.
- **Short copy.** Every additional word is another failure point. Cut before generating, not after. If the brief's
  copy cannot cut, that is the clean-plate signal (§1).
- **Spell unusual words.** Names, coinages, and non-dictionary spellings get spelled out letter by letter in the
  direction, so the model treats them as exact strings rather than correcting them into common words.
- **Diacritics are fragile.** Accented characters break on several models — a name with accents may render stripped.
  Flag it, keep such strings short, and prefer compositing when the accent is the point.
- **Invented copy goes through the purge.** Headlines you invent are specific, short phrases, never generic slogans.
  If the user did not ask for copy, ask or leave text out — invented taglines are a decision, not a garnish.

## 4. Hierarchy and placement systems

- **Bounding box where supported.** On Ideogram 4.x, place each string by bounding box — the box is the layout, and
  type sized to its box behaves. Give the headline the largest box, keep boxes clear of the subject's face, and leave
  gutters between boxes so strings cannot merge.
- **Band, zone, and percentage elsewhere.** On models without boxes, place by band ("top band", "lower third"), zone
  ("upper-left quadrant"), and percentage of frame height for scale ("headline cap height roughly a tenth of the
  frame"). Percentages here describe layout share, never aspect ratio.
- **Alignment and reading order.** State alignment (left, centered, right) and the order the eye should travel:
  headline first, then subject, then subhead, then footer — or subject first when the image is the hook and type is
  the caption.
- **Reserved negative space.** The scene direction must protect the type area: a calm sky, a plain wall, a darkened
  band, shallow detail. Illustration crowding type is the top cause of garble; reserve the space in the scene clause
  itself, not as an afterthought.
- **Layer type and image in depth.** Decide which sits in front: the figure overlapping the headline, or the headline
  over the figure. This z-layering is a poster's strongest occlusion device — and it still counts toward the quality
  gate's occlusion and depth checks.
- **One text system per composition.** Type plus a busy background equals garbled type. Background signage, labels,
  and props with lettering compete with the real copy; fence them out or make them deliberately illegible shapes.

## 5. Type treatment

Design the type, don't decorate it. For each string or the system as a whole, state: typeface character (condensed
grotesque, slab serif, hand-painted sign lettering), weight, case (all caps, title case, lowercase), color against its
ground, alignment, and finish (flat print, foil, painted, dimensional). For inflated or bubble letterforms, name the
volume, softness, and dimensionality explicitly — puffy, balloon-like, soft 3D volume — never just "bubble text".
Contrast is legibility: light type needs a dark, calm ground; if the ground cannot be calmed, the type moves or the
plate goes clean.

## 6. Literal-rendering guard, logos, and product truth

Models render what they see in the prompt, including things that were never meant as copy. Fence the non-copy:

- **Field names and labels** ("Headline:", "Palette:", section headers in structured prompts) must be marked as
  direction, not rendered text — or kept in fields the model does not render.
- **Hex codes, palette legends, and swatch labels** will happily appear printed on the image if left unfenced. Name
  colors in words inside the image direction; keep codes in the fence or out entirely.
- **The no-other-text fence closes every text prompt:** no other text, letters, numbers, signage, labels, logos, or
  watermarks. Without it, backgrounds sprout gibberish signage.
- **Logo and product truth: composite, do not regenerate.** A regenerated logo is a near-miss logo — wrong
  letterforms, wrong spacing, wrong mark. Generate the plate, composite the real artwork. Same for exact product
  packaging and labels.

## 7. Model notes

Per-model ceilings and syntax live in `model-dialects.md` — check the target model's section before promising legible
text, and never promise it on a model that cannot do it. In brief: Ideogram is the strongest text renderer and the one
with true bounding-box layout (4.x); GPT Image and Nano Banana handle headline-plus-short- passage reliably with
quoted strings; Midjourney V9's thinking mode makes short quoted text legitimate where earlier versions mangled it;
Seedream needs quoted strings and short copy; some stylized models should carry no text at all — clean plate or
nothing. Ceilings move with versions; the dialect file is the authority, this section is the map.

## 8. Failure modes and fixes

| Failure | Cause | Fix |
|---|---|---|
| Garbled letterforms | Copy too long; busy ground behind type | Cut copy; reserve calm space; cross to clean plate |
| Duplicated string | No occurrence count | "Render exactly once" per string; strengthen the fence |
| Hierarchy collapsed | All strings directed "large" | Relative scale per string; largest box to the headline |
| Text creep in background | Unfenced scene signage | No-other-text fence; strip lettering from props |
| Mirrored or reversed glyphs | Type on glass, reflections, vehicles | Move type to a flat frontal surface; name it in negatives |
| Dropped diacritics | Accented strings beyond the model's ceiling | Shorten, flag it, or composite the string |
| Description rendered as copy | Copy buried in a style field | Separate exact text from typography (§3) |
| Hex codes / labels printed | Unfenced direction metadata | Fence or remove codes and field names (§6) |
| Logo almost right | Regenerated instead of composited | Clean plate + composite the real artwork |
| Type crowded by illustration | Scene composed before layout | Layout-first order (§2); reserved negative space |

Negatives for exact-text work, where the dialect takes them: warped text, misspelled words, extra letters, duplicated
text, mirrored glyphs, gibberish signage, watermark-like artifacts. Negatives support the direction; they never
replace it.

## 9. Worked poster brief skeleton

Copy: headline "NIGHT MARKET", subhead "Every Friday after dark", footer "Riverside Steps · Gates 7pm". Three strings,
hierarchy clear, inside the threshold.

```
Deliverable: event poster, read at arm's length and across a street.
Headline text: "NIGHT MARKET" — render exactly once, largest element,
  top band, centered, cap height roughly a tenth of the frame.
Subhead text: "Every Friday after dark" — render exactly once, medium,
  directly under the headline, centered.
Footer text: "Riverside Steps · Gates 7pm" — render exactly once, small,
  bottom band, centered, clear margin from all edges.
Layout: top quarter and bottom band reserved as calm dark sky and
  shadowed stone; no illustration detail enters the type zones.
Scene: [full blueprint — subject, camera, depth stack, light, palette —
  composed in the middle band, figure overlapping the headline's
  baseline by a hand and a lantern, type otherwise clear].
Type treatment: condensed grotesque, heavy weight, all caps headline,
  warm off-white on deep indigo; subhead lighter weight, title case;
  footer small caps, letter-spaced.
Palette and finish: indigo ground, amber lantern accent, off-white type;
  flat print finish, slight paper grain.
Fence: no other text, letters, numbers, signage, labels, logos, or
  watermarks anywhere in the image.
```

If the same brief arrived with a lineup, prices, and terms, the skeleton changes at step 2: headline generated or
composited, everything below it set outside the model on the clean plate the scene clause already reserves.

## 10. Final check

- [ ] Copy inside the threshold, or clean-plate route chosen and stated
- [ ] Layout directed before scene; safe zones and reserved space named
- [ ] Each string quoted exactly, separated from its typography, counted once
- [ ] Hierarchy by relative scale; placement by box, band, or percentage
- [ ] Type treatment designed: character, weight, case, color, alignment
- [ ] Literal-rendering fence closed; logo/product truth composited
- [ ] Model ceiling checked in `model-dialects.md` before promising legibility
