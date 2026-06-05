# Workshop Development Workflow

> **New here?** See the [README](../README.md) for installation and setup
> instructions before running any skills.

This document describes the end-to-end process for using the SWC plugin to design
and produce a workshop. Follow the stages in order — each stage produces artifacts
that feed the next.

---

## Overview

```
Stage 0  swc-workshop-personas    Define your audience
Stage 1  swc-event-orchestrator   Design the schedule
          ↓ iterate on outline/    Refine before scaffolding
Stage 2  swc-repo-scaffold        Generate the lesson repo
Stage 3  [content writing]        Write episode content
Stage 4  swc-episode-review       Review each episode individually
Stage 5  swc-narrative-review     Review cross-episode coherence
Stage 6  swc-equity-review        Equity and inclusion pass
Stage 7  swc-instructor-guide     Generate instructor guide
Stage 8  swc-jupyter-book         Render final lesson site
Stage 9  swc-digital-accessibility-review  Accessibility pass (requires rendered HTML)
```

---

## Stage 0 — Define Your Audience (`swc-workshop-personas`)

**Run first, before anything else.**

This skill produces `workshop-personas.md` — structured profiles of the specific
people who will attend this delivery. Personas inform topic selection (Stage 1) and
content writing (Stage 3), especially domain language and exercise datasets.

**Why it matters:** The same episode on testing reads and exercises differently for
a geoscientist analyzing raster data versus a social scientist coding survey
analysis. Establishing personas before designing the schedule prevents the content
from defaulting to generic examples.

**Output:** `workshop-personas.md` in the project root.

**Reference:** `skills/swc-workshop-personas/SKILL.md`

---

## Stage 1 — Design the Schedule (`swc-event-orchestrator`)

**Prerequisite:** `topic-inventory.md` must exist in the project root.

### Step 1a — Create your config

If you don't have a `outline/workshop-config.yaml`, invoke the skill and it will generate
a starter config with all topics pre-selected. Edit the config before proceeding:

1. Open `outline/workshop-config.yaml`
2. Fill in `event.purpose.summary`, `series_context`, and `out_of_scope` — this
   is the most important input; it drives backward design
3. Review `topics.include` and remove topics you don't want to teach
4. Move topics that belong to a future event to `topics.exclude` or `topics.mention_only`
5. Set `entry_requirements.assumed` and `entry_requirements.not_assumed`

The config schema is documented in:
`skills/swc-event-orchestrator/workshop-config-schema.md`

### Step 1b — Run the orchestrator

Invoke `/swc-event-orchestrator`. The skill will confirm your config parameters
before writing anything.

**Output written to `outline/`:**
```
outline/
  plan.md              — quick-view schedule table + day-by-day detail
  cut-topics.md        — every cut topic with explicit reason
  episodes/
    01-<slug>.md       — one episode brief per selected episode
    02-<slug>.md
    ...
```

### Step 1c — Iterate on the episode briefs ⚠

**Do this before running Stage 2.** The episode briefs are design artifacts —
changing an objective or swapping an episode here is trivial. Making the same
change after the lesson repo is scaffolded means editing generated infrastructure.

Things to review and adjust:
- Episode objectives — are they the right Bloom's level for your audience?
- Day arcs — does each day tell a coherent story?
- Episode durations — do the time estimates feel right for your pacing?
- Cut topics — anything in `cut-topics.md` that should actually be included?

Iterate by editing `outline/episodes/*.md` and `outline/plan.md` directly, or
re-run the orchestrator with an updated `outline/workshop-config.yaml`.

**Reference:** `skills/swc-event-orchestrator/SKILL.md`

---

## Stage 2 — Generate the Lesson Repo (`swc-repo-scaffold`)

**Prerequisite:** Stage 1 complete and episode briefs reviewed.

Takes the finalized episode briefs and generates a complete, renderable lesson
repository — all episode files with correct frontmatter, section stubs, and
placeholder content; config files for the target format; README; index.

**Inputs:**
- `outline/episodes/*.md` (episode briefs from Stage 1)
- `outline/plan.md`
- Target format: Workbench or Jupyter Book 2.0

**Output:** A complete lesson repo directory, ready for content to be written into.

**Reference:** `skills/swc-repo-scaffold/SKILL.md`

---

## Stage 3 — Write Episode Content

**Prerequisite:** Stage 2 complete. Stage 0 (`workshop-personas.md`) strongly recommended.

No dedicated skill exists yet for this stage. Content writing can be done manually
or with a general-purpose Claude Code session, using the scaffolded episode files
as the container and the episode brief YAML frontmatter (objectives, questions,
keypoints) as the content specification.

**Guidance:**
- Write to the objectives — every learning objective should be directly served by
  the narrative or an exercise
- Use domain examples drawn from `workshop-personas.md` if available
- Write exercises before narrative — knowing what participants will do makes the
  explanation sharper
- Keep the content placeholder comment (`<!-- Episode content placeholder -->`)
  until you are ready to replace it — it signals to review skills that the episode
  is not yet complete

---

## Stage 4 — Episode Review (`swc-episode-review`)

Reviews each episode individually for pedagogical quality: clarity of objectives,
exercise alignment, appropriate cognitive load, accurate keypoints.

Run once per episode, or on any episode that was substantially revised.

**Reference:** `skills/swc-episode-review/SKILL.md`

---

## Stage 5 — Narrative Review (`swc-narrative-review`)

**Prerequisite:** All episodes have draft content (Stage 3 complete).

Reads all episodes together and checks for cross-episode coherence: consistent
terminology, working callbacks and foreshadowing, coherent day arcs, no
prerequisite references to content that was cut.

This is the only review pass that sees the whole workshop at once.

**Output:** `outline/narrative-review.md` with flagged issues and suggested fixes.

**Reference:** `skills/swc-narrative-review/SKILL.md`

---

## Stage 6 — Equity Review (`swc-equity-review`)

Reviews all episodes for equity, inclusion, and representation. Checks that
examples and framing are accessible across the range of researcher backgrounds,
career stages, and identities likely to be present in the room.

**Reference:** `skills/swc-equity-review/SKILL.md`

---

## Stage 7 — Instructor Guide (`swc-instructor-guide`)

**Prerequisite:** Stages 4–6 complete (or close to it). Works best with
`workshop-personas.md` present.

Generates `instructor-guide.md` — timing guidance, facilitation notes, anticipated
learner misconceptions, pacing notes, and domain adaptation guidance. Written for
a human instructor who may not be the same person who designed the curriculum.

Can be regenerated for each delivery if the audience or personas change.

**Reference:** `skills/swc-instructor-guide/SKILL.md`

---

## Stage 8 — Render (`swc-jupyter-book`)

Renders the final lesson site in the target format (Jupyter Book 2.0 or Workbench).

**Reference:** `skills/swc-jupyter-book/SKILL.md`

---

## Stage 9 — Accessibility Review (`swc-digital-accessibility-review`)

**Prerequisite:** Stage 8 complete. Requires a rendered HTML file or hosted URL —
cannot run on Markdown source.

Reviews rendered episode pages for digital accessibility: alt text, heading structure,
color contrast, keyboard navigation, and screen-reader-compatible formatting.
Run once per episode page, or on any page that was substantially revised after rendering.

**Reference:** `skills/swc-digital-accessibility-review/SKILL.md`

---

## Quick Reference

| Stage | Skill | Key output |
|---|---|---|
| 0 | swc-workshop-personas | `workshop-personas.md` |
| 1 | swc-event-orchestrator | `outline/plan.md`, `outline/episodes/`, `outline/cut-topics.md` |
| 2 | swc-repo-scaffold | Full lesson repo with scaffolded episode files |
| 3 | *(content writing)* | Episode narrative, exercises, solutions |
| 4 | swc-episode-review | Per-episode review notes |
| 5 | swc-narrative-review | `outline/narrative-review.md` |
| 6 | swc-equity-review | Equity review notes |
| 7 | swc-instructor-guide | `instructor-guide.md` |
| 8 | swc-jupyter-book | Rendered lesson site |
| 9 | swc-digital-accessibility-review | Accessibility review notes |

---

## Key Files Reference

| File | Purpose |
|---|---|
| `outline/workshop-config.yaml` | Curriculum developer's primary input to the orchestrator |
| `workshop-personas.md` | Audience profiles that inform content and domain examples |
| `outline/plan.md` | Schedule, time budget, prerequisite chain |
| `outline/cut-topics.md` | Institutional memory — every cut topic with its reason |
| `skills/swc-event-orchestrator/episode-brief-schema.md` | Schema for episode brief files |
| `skills/swc-event-orchestrator/workshop-config-schema.md` | Schema for `outline/workshop-config.yaml` |
| `skills/blooms-verbs.md` | Bloom's Revised Taxonomy verb list for writing objectives |
| `topic-inventory.md` | Full curriculum topic landscape (source material) |
