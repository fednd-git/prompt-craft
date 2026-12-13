# Prompt Craft

An image-prompting skill for AI agents. Not a template pack — a prompting engine.

Most image prompts fail the same way: the model fills every silence with the most
average picture in its training data. Subject centred, camera at eye level, soft
even light, empty foreground, blurred nothing behind. Prompt Craft exists to leave
the model no silence. Every clause is a concrete visual decision a director of
photography or an art director would make — composition, camera height and angle,
foreground, occlusion, layered depth, motivated light, named palette, texture,
imperfection, typography — written in the target model's own dialect.

Complexity here means decision density, not word count. A prompt can be long and
still be thin. Length pays only as constraints.

## What is inside

- **SKILL.md** — the operating system: non-negotiables, workflow, the Shot
  Blueprint, assembly orders, and a 26-check quality gate every prompt must pass.
- **references/composition.md** — decision order, frame, depth, light, palette,
  anti-defaults. The frame as a place the viewer is standing.
- **references/character-workflow.md** — a full AI-film character sheet and
  consistency system: identity lock, turnaround, expression, wardrobe and
  style/look sheets, built as a production pipeline with functional panels only.
- **references/style-dna.md** — decode any style reference into technique axes.
  A style reference gives technique only, never content: no characters, faces,
  clothing, poses or compositions carried over. Ever.
- **references/json-prompting.md** — structured JSON prompting as a first-class
  mode alongside prose and labelled prose. Format is the holder's decision;
  none of the three is the default.
- **references/model-dialects.md** — nine model families (Midjourney, Nano Banana,
  GPT Image, Seedream, HY Image, Flux, Ideogram, Recraft and more): dialect,
  budget band, thinking modes, negatives, references, failure modes.
- **references/banned-vocabulary.md** — the purge list. Vibe words, prestige
  words and meta-language that make prompts render wishes instead of pictures.
- **references/vocabulary.md** — exact terms for casting, camera, light, colour,
  texture and acting. Word as decision.
- **references/quality-gate.md** — every gate check with pass, fail and fix.
- **references/reference-workflow.md** — assign every reference image a job, a
  scope and a fence.
- **references/text-in-image.md** — exact strings, hierarchy, placement, and when
  to set type outside the model instead.
- **references/deconstructions.md** — worked examples of strong prompts taken
  apart decision by decision.
- **references/taste-calibration.md** — the bar. What good looks like, and how
  to judge it with evidence instead of adjectives.

## The laws

1. **Decisions, not adjectives.** If you cannot point at where a word shows up
   in the frame, it is not a decision.
2. **Style reference means style only.** Extract rendering technique — linework,
   shading, texture, medium, proportions, palette. Never its subjects.
3. **Legibility outranks novelty.** The viewer reads the subject in one glance
   or the framing fails, however original it is.
4. **Format is the holder's choice.** Prose, labelled prose or JSON — the skill
   recommends, the holder decides.
5. **No prompt ships past a failed gate check.** Fix it, then deliver.

## Install

For Claude Code and other agents that read the Agent Skills format:

```bash
git clone https://github.com/fednd-git/prompt-craft.git ~/.claude/skills/prompt-craft
```

For any other agent, point it at `SKILL.md` and let it pull the reference files
as the skill directs. The skill is plain Markdown — no dependencies, no scripts,
nothing to run.

## Use

Ask your agent for a prompt for any image model, a character sheet for an AI
film, a JSON prompt, or hand it a reference image and ask for the style decoded
into an original scene. The skill fills the blueprint, writes in the model's
dialect, purges banned vocabulary, and runs the gate before delivering.

## Licence

CC BY-NC 4.0 — free to use, share and adapt for non-commercial purposes, with
credit. Commercial use needs the author's permission. See [LICENSE](LICENSE).

Built by MotionDSN.
