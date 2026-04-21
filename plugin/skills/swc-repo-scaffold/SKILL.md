# Skill: swc-repo-scaffold

**Trigger:** This skill runs when the user invokes `/swc-repo-scaffold`.

**Purpose:** Takes finalized episode briefs from `swc-event-orchestrator` and generates a
complete, renderable lesson repository in one shot — all episode files with teaching
scaffolding, a format-specific config file, README, index, and an instructor NOTES file.
This is Stage 2 of the workshop development pipeline; it runs after the outline has been
reviewed and approved.

**Guard check:** On invocation, verify that `outline/episodes/` exists and contains at
least one `.md` file. If not, halt immediately and print:

```
No episode briefs found in outline/episodes/.
Please run /swc-event-orchestrator first to generate the outline plan and episode briefs,
then review and finalize the episode briefs before invoking this skill.
```

Do not proceed and do not write any files.

---

## Section 2 — Parameter Collection and Confirmation

Read `outline/plan.md` to extract default values before prompting. Specifically, read:

- The lesson title (from the plan heading or Event Parameters section)
- Event duration in days and hours/day (from Event Parameters)
- Audience level (from Event Parameters)
- Whether a Capstone section is present (Section 7 of plan.md)

Then collect the following from the user:

**Required:**
- `target_format` — Target output format. Accepted values: `jupyter-book-2` | `workbench`.
  Default: `jupyter-book-2`. If the user provides any other value, halt and print:
  `Unknown format "[value]". Accepted values: jupyter-book-2, workbench.`

**Optional (press Enter to accept default):**
- `lesson_title` — Human-readable lesson title. Default: title extracted from `outline/plan.md`.
- `instructor_names` — Comma-separated list of instructor names. Used in `myst.yml` authors
  and README. Default: omit authors block.
- `license` — License identifier. Default: `CC-BY-4.0`.
- `carpentry` — Workbench only: carpentry code. Default: `incubator`.
- `github_repo` — GitHub org/repo slug (e.g. `myorg/my-lesson`). Used in `myst.yml`
  metadata only. Default: omit.

After collecting parameters, display the following confirmation summary and wait for the
user to type `yes` or `no` before writing anything:

```
Ready to scaffold. Please confirm:

  Format:    [jupyter-book-2 | workbench]
  Output:    project root
  Title:     [lesson_title]
  Episodes:  [N] episodes from outline/episodes/
  Capstone:  [yes / no]
  License:   [license]
  [Instructors: [names] — if provided]
  [Carpentry: [code] — Workbench only]

Proceed? (yes / no)
```

If the user answers `no`, stop. Do not write any files.

---

## Section 3 — Workflow Steps

Execute these steps in order after the user confirms.

### Step 1: Read Source Files

- Read all `.md` files in `outline/episodes/` in ascending `NN-` prefix order
- Read `outline/plan.md` in full
- Read `outline/cut-topics.md` if it exists; note if absent (affects Step 6)

### Step 2: Build Episode Registry

From the frontmatter of every episode brief, build a lookup table:

```
label → { title, output_filename }
```

Where `output_filename` is the brief's own filename (e.g. `03-working-with-ai-code.md`).
This registry is used in Step 3 to resolve prerequisite labels to human-readable titles
and to construct links in the prerequisite callout block.

### Step 3: Write Output Episode Files

For each episode brief in `outline/episodes/` (in `NN-` prefix order):

1. Create `episodes/NN-<label>.md` in the project root (same filename as the brief).
2. Write frontmatter — format-dependent; see Section 4.
3. Copy the `questions`, `objectives`, and `keypoints` fenced-div blocks verbatim from
   the brief.
4. If `options.prerequisites` is present in the brief frontmatter:
   - For each label in the list, look it up in the episode registry from Step 2.
   - If the label is found: use its title and output_filename to build a markdown link.
   - If the label is NOT found: insert the label as-is with a resolution warning comment:
     `<!-- label not resolved — check outline/episodes/ -->`
   - Insert the complete `prereq` callout block after the `objectives` block and before
     the teaching section. See Section 4 for the exact format.
5. Replace the line `<!-- Episode content placeholder — filled by swc-repo-scaffold -->`
   with the teaching section and exercises section. See Section 4 for the exact format.

### Step 4: Write Capstone Episode (if applicable)

Check whether `outline/plan.md` contains a section headed `## 7. Capstone` (or equivalent
Capstone section). If present and non-empty:

- Set `NN` to the last episode's number + 1, zero-padded to two digits.
- Generate `episodes/NN-capstone.md` using the capstone scope description and required
  thread list from the plan. See Section 4 for the exact format.

If the plan has no Capstone section, or `capstone: false` was set, skip this step
entirely. Do not write a capstone file.

### Step 5: Write Config File

**Jupyter Book 2.0** — Write `myst.yml` to the project root. See Section 4 for the exact
format. The `toc` lists `index.md` first, then each episode file in `NN-` order, capstone
last if present.

**Workbench** — Write `config.yaml` to the project root. See Section 4 for the exact
format. The `episodes` list contains episode filenames in `NN-` order, capstone last if
present.

### Step 6: Write Supporting Files

Write the following files to the project root:

- `README.md` — Populated from plan metadata. See Section 4.
- `index.md` — Overview, prerequisites, and schedule table from plan. See Section 4.
- `NOTES.md` — Cut topics for instructor reference. If `outline/cut-topics.md` exists,
  reproduce its table verbatim. If absent, write the "not found" placeholder. See Section 4.

**Jupyter Book 2.0 only** — additionally write:
- `pixi.toml` — starter Python environment file with mystmd pre-installed and a
  commented block for lesson-specific dependencies. See Section 4.

**Workbench only** — additionally write:
- `instructors/introduction.md` — placeholder instructor notes file
- `learners/setup.md` — placeholder setup instructions file
- `profiles/` — create the directory; leave empty

### Step 7: Confirm to User

Print a tree-style summary of all files written:

```
Lesson repo scaffolded in the project root.

  ./
  ├── episodes/
  │   ├── 01-<label>.md
  │   ├── 02-<label>.md
  │   [... one line per episode, capstone last if present]
  ├── [myst.yml | config.yaml]
  ├── index.md
  ├── README.md
  ├── NOTES.md
  ├── pixi.toml              ← Jupyter Book 2.0 only
  └── outline/   ← orchestrator output (unchanged)
[Workbench only, also:]
  ├── instructors/
  │   └── introduction.md
  ├── learners/
  │   └── setup.md
  └── profiles/

Next step: write episode content into the episodes/ files.
Each file contains instructional placeholder comments showing what to write
and approximately how long each section should take.
Run /swc-episode-review on each completed episode when you're ready for a review.
```

If any prerequisite labels were unresolvable (Step 3), append a warning:

```
⚠ Unresolved prerequisite labels (check outline/episodes/ for typos):
  - [label-1] in episode NN-<slug>.md
  - [label-2] in episode NN-<slug>.md
```

---

## Section 4 — Output File Specifications

### Episode Frontmatter — Workbench Format

Strip the brief frontmatter to the three fields Workbench requires:

```yaml
---
title: "[from brief title field]"
teaching: [from options.teaching]
exercises: [from options.exercises]
---
```

### Episode Frontmatter — Jupyter Book 2.0 Format

Keep the full brief frontmatter verbatim. All fields in the brief (including the `options`
block) are valid MyST frontmatter and should be preserved without modification.

### Prerequisite Callout Block

Insert this block after the `objectives` fenced-div and before the Teaching Content
section. Omit entirely if the episode has no `options.prerequisites`.

The same syntax works for both Workbench and Jupyter Book 2.0:

```
::: prereq
## Prerequisites
This episode assumes you have completed:
- [Title of Episode A](NN-label-a.md)
- [Title of Episode B](NN-label-b.md)
:::
```

Use the resolved title and output filename from the episode registry for each link.

### Teaching and Exercises Section

This block replaces the line
`<!-- Episode content placeholder — filled by swc-repo-scaffold -->` in each episode file.

Substitute `[teaching]` with the `options.teaching` value and `[exercises]` with the
`options.exercises` value from the brief frontmatter.

The same block is used for both output formats:

```markdown
## Teaching Content

<!-- [teaching] min — Write your teaching narrative here. -->
<!-- Address each learning objective above through explanation, demonstration, or guided discussion. -->
<!-- Tip: use concrete examples drawn from the learner personas for your delivery. -->

## Exercises

::::::::::::::::::::::::::::::::::::::::::::: challenge
## Challenge: [title from brief]

<!-- Write a challenge that asks learners to apply the skills from this episode. -->
<!-- This should take approximately [exercises] minutes. -->

::::::::::::::::::::::: solution

<!-- Solution goes here. -->

::::::::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::
```

### Capstone Episode File (`NN-capstone.md`)

**Workbench frontmatter:**
```yaml
---
title: "Capstone Project"
teaching: 0
exercises: 0
---
```

**Jupyter Book 2.0 frontmatter** — use the capstone scope summary as the description:
```yaml
---
title: "Capstone Project"
description: "[Capstone scope description from outline/plan.md Section 7, first sentence]"
---
```

**Body (same for both formats):**

```markdown
::: callout
## Optional Episode
This capstone project is **optional**. It draws on skills from all preceding episodes
and is intended for participants who finish the scheduled content early, or for
self-directed follow-up after the workshop.

Required prerequisite episodes:
- [Thread 1 title]
- [Thread 2 title]
[... one line per required thread from plan.md Capstone section]
:::

:::::: objectives
- Apply skills from all preceding episodes to a self-directed research problem
::::::

## Capstone Scope

[Capstone scope description reproduced verbatim from outline/plan.md Section 7]

## Your Task

<!-- Write your capstone challenge here, drawing on the scope above. -->
<!-- Participants should work independently or in pairs. -->

:::::: keypoints
- [Instructor to fill after capstone design is complete]
::::::
```

If the Capstone section in plan.md does not list required threads, omit the bullet list
from the `callout` block but keep the rest of the body.

### `myst.yml` (Jupyter Book 2.0)

```yaml
version: 1
project:
  title: "[lesson_title]"
  license: [license]
  authors:                          # omit this block entirely if no instructor_names provided
    - name: "[Instructor Name 1]"
    - name: "[Instructor Name 2]"   # repeat for each name; omit if only one
  github: [github_repo]             # omit this line if github_repo not provided
  toc:
    - file: index.md
    - file: episodes/01-[label].md
    - file: episodes/02-[label].md
    # ... one entry per episode in NN order
    - file: episodes/NN-capstone.md  # include only if capstone was generated
```

### `config.yaml` (Workbench)

```yaml
carpentry: "[carpentry]"
title: "[lesson_title]"
life_cycle: "pre-alpha"
license: "[license]"

episodes:
- 01-[label].md
- 02-[label].md
# ... one entry per episode filename in NN order
# include NN-capstone.md last if capstone was generated

instructors:
- introduction.md

learners:
- setup.md

profiles: []
```

### `README.md`

```markdown
# [lesson_title]

**Duration:** [N] day(s) × [H] hours/day
**Audience:** [audience level]
**Format:** [Jupyter Book 2.0 | Carpentries Workbench]
[**Instructors:** [names] — include only if instructor_names provided]

## Description

<!-- Add a 1–2 paragraph description of this lesson. -->

## Setup Instructions

<!-- Add learner setup instructions here. -->
<!-- See learners/setup.md for the detailed setup page (Workbench). -->

## Instructor Information

<!-- Add instructor-facing notes here, or refer to the instructor guide. -->
```

Extract `N`, `H`, and audience level from `outline/plan.md` Section 1 (Event Parameters).

### `index.md`

```markdown
# [lesson_title]

<!-- Add a 1–2 paragraph overview of this lesson. -->

## Prerequisites

Participants are expected to arrive with:
[List each item from entry_requirements.assumed in outline/plan.md, as a bullet list.]
[If entry_requirements is empty or absent, write: "No specific prerequisites."]

## Schedule

| Episode | Day | Slot | Duration |
|---|---|---|---|
| [Episode Title] | [N] | [morning/afternoon] | [teaching + exercises] min |
```

Extract one row per episode from `outline/plan.md` Section 4 (Day-by-Day Schedule), in
sequence order. Include the capstone row last if present, marked `(optional)` in the
Episode column.

### `NOTES.md`

```markdown
# Instructor Notes — Cut Topics

The following topics were considered for this workshop but cut during planning.
This file is for instructor reference when answering learner questions about scope.

[Reproduce the full table from outline/cut-topics.md verbatim here.]
```

If `outline/cut-topics.md` was not found, write instead:

```markdown
# Instructor Notes — Cut Topics

<!-- No cut topics were recorded. outline/cut-topics.md was not found. -->
```

### `pixi.toml` (Jupyter Book 2.0 only)

Derive `name` from `lesson_title`: lowercase, replace spaces and special characters
with hyphens, collapse consecutive hyphens. Example: "Intro to AI Tools" → `intro-to-ai-tools`.

```toml
[project]
name = "[lesson-title-slug]"
version = "0.1.0"
channels = ["conda-forge"]
platforms = ["linux-64", "osx-arm64", "osx-64", "win-64"]

[dependencies]
python = ">=3.11"
mystmd = "*"
# Add lesson-specific Python dependencies here as you write episode content, e.g.:
# numpy = "*"
# pandas = "*"
# matplotlib = "*"

[tasks]
build = "myst build --html"
preview = "myst start"
```

---

### Workbench Placeholder Files

**`instructors/introduction.md`:**
```markdown
# Instructor Notes

<!-- Add instructor-only facilitation notes here. -->
<!-- This file is visible only in the instructor view of the rendered lesson. -->
```

**`learners/setup.md`:**
```markdown
# Setup

<!-- Add learner setup instructions here. -->
<!-- Include software installation, account creation, and data download steps. -->
```

---

## Section 5 — Constraints and Edge Cases

- **No `outline/episodes/` directory or no `.md` files found:** Halt immediately with
  the guard-check message from Section 1. Do not write any files.

- **Unknown `target_format` value:** Halt before writing any files. Print:
  `Unknown format "[value]". Accepted values: jupyter-book-2, workbench.`

- **Root-level files already exist (rerun):** Overwrite all files written by this skill.
  Do not merge or append. `outline/` is never modified. This mirrors the behavior of
  `swc-event-orchestrator`, which overwrites `outline/` on rerun. **Important:** if
  episode content has already been written into the scaffolded `episodes/` files, rerunning
  this skill will overwrite that content. Note this explicitly in the confirmation prompt
  if any `episodes/` files already exist in the project root:
  ```
  ⚠ episodes/ already exists in the project root. Rerunning will overwrite all episode
    files. Any content written since the last scaffold run will be lost.
  ```

- **`pixi.toml` already exists on rerun (Jupyter Book 2.0):** The user may have added
  lesson-specific dependencies to `pixi.toml` since the last scaffold run. Do NOT
  overwrite it. Print instead:
  ```
  ⚠ pixi.toml already exists and was not overwritten.
    To regenerate it, delete pixi.toml and rerun /swc-repo-scaffold.
  ```

- **`outline/cut-topics.md` not found:** Write `NOTES.md` with the "not found" placeholder
  comment (see Section 4). Do not halt.

- **Episode brief has no `options.prerequisites` field:** Valid per schema (field is
  optional). Omit the `prereq` callout block for that episode entirely. Do not halt.

- **`options.prerequisites` contains a label not found in the episode registry:** Insert
  the label text as-is with a `<!-- label not resolved — check outline/episodes/ -->`
  comment inline. Continue processing remaining episodes. Collect all unresolved labels
  and report them in the post-write confirmation message (Step 7).

- **`outline/plan.md` has no Capstone section (or capstone is false):** Skip Step 4
  entirely. Do not write `NN-capstone.md`. Do not include a capstone entry in `myst.yml`
  or `config.yaml`.

- **Capstone section present but required threads list is empty:** Generate the capstone
  episode file with the scope description but omit the bullet list from the `callout`
  block. Do not halt.

- **No instructor names provided:** Omit the `authors` block from `myst.yml` entirely.
  Omit the `**Instructors:**` line from `README.md`. Do not write empty fields.

- **`github_repo` not provided:** Omit the `github:` line from `myst.yml`. Do not write
  an empty value.
