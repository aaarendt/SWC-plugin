# Skill: swc-event-orchestrator

**Trigger:** This skill runs when the user invokes `/swc-event-orchestrator`.

**Purpose:** Takes a full topic inventory and event parameters and produces a
validated, pedagogically coherent multi-day workshop plan written to disk.
This is the entry-point skill — it runs before any episode-level skills.
Its output feeds directly into `swc-repo-scaffold`.

---

## Section 2 — Input Parameter Collection

On invocation, check for `outline/workshop-config.yaml`.

### If `outline/workshop-config.yaml` IS found:

1. Read and parse the file
2. Display a confirmation summary to the user:

```
Workshop config found. Please confirm before I proceed:

  Event: [days] days × [hours_per_day] hrs/day ([audience] audience)
  Breaks: morning [morning]min | lunch [lunch]min | afternoon [afternoon]min
  Usable time per day: [usable] min | Total: [total] min
  Capstone: [yes/no]
  Topic inventory: [path]
  Topics included: [count] | excluded: [count] | mention-only: [count]
  Entry requirements assumed: [list or "none"]
  Entry requirements not assumed: [list or "none"]
  Purpose: [purpose.summary truncated to 1 line, or "not specified"]

Proceed? (yes / no / show full topic list)
```

3. Wait for confirmation before writing any files.

### If `outline/workshop-config.yaml` is NOT found:

1. Inform the user:

```
No outline/workshop-config.yaml found.

I'll collect your event parameters now, then generate a starter config
with all available topics listed. You can edit the config to select the
topics you want, then re-invoke /swc-event-orchestrator to generate the plan.
```

2. Collect interactively:
   - `days` — total event duration in days (required; integer)
   - `hours_per_day` — scheduled hours per day including breaks (required; integer)
   - `audience` — `beginner` | `intermediate` | `mixed` (required)
   - `capstone` — yes/no (optional; default no)

3. Read `outline/topic-inventory.md` and derive every `####` slug using the slug derivation
   rule in `workshop-config-schema.md`.

4. Write `outline/workshop-config.yaml` with:
   - The collected event parameters
   - Default break values (morning: 30, lunch: 60, afternoon: 30)
   - Every `####` slug listed under `topics.include` (all selected by default)
   - Empty `topics.exclude` and `topics.mention_only` sections
   - Empty `entry_requirements` sections with the full controlled vocabulary commented in

5. Stop and instruct the user:

```
I've written outline/workshop-config.yaml with all [N] available topics pre-selected.

Next steps:
  1. Open outline/workshop-config.yaml and review the topic list
  2. Move topics you want to cut to the 'exclude' list
  3. Move cutting-edge topics you want mentioned (but not taught) to 'mention_only'
  4. Set your entry_requirements.assumed and entry_requirements.not_assumed
  5. Re-invoke /swc-event-orchestrator when ready

The config schema is documented in:
  plugin/skills/swc-event-orchestrator/workshop-config-schema.md
```

**Do not proceed to plan generation on this first run.** The config file must be
reviewed and edited by the curriculum developer before the plan is generated.

---

## Section 3 — Workflow Steps

Execute these steps in order after the user confirms the config in Section 2.

### Step 1: Read Source Material

- Read `outline/workshop-config.yaml`
- Extract `event.workshop_type` from the config; store as `workshop_type`.
  Default to `traditional` if the field is absent or the value is not recognised.
  If the value is not `traditional` or `genAI`, default to `traditional` and note in
  `outline/plan.md` under Event Parameters:
  `⚠ Unrecognised workshop_type value "[value]" — defaulting to traditional`
- Read the topic inventory at the path in `event.topic_inventory` (default: `outline/topic-inventory.md`)
- Read `plugin/skills/blooms-verbs.md` — Bloom's Revised Taxonomy verb list
- Read `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` — output format
- Read `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` — slug rules and entry requirements vocabulary
- Read `plugin/skills/carpentries-lesson-design.md` — Carpentries backwards design, concept maps, formative assessment, episode structure rationale, and pacing guidance; apply throughout steps 2–9
- **If `workshop_type: genAI`:** Read `plugin/skills/genai-teaching-reference.md` in full
  and apply it throughout steps 6–10. If `workshop_type: traditional` or absent: skip this
  file entirely — do not read it, do not apply any genAI-specific behaviour.

### Step 1a: Validate Config Slugs

- Derive the complete list of valid `####` slugs from the topic inventory using
  the slug derivation rule in `workshop-config-schema.md`
- Also derive the list of valid `###` section slugs
- Check every slug in `topics.include`, `topics.exclude`, and `topics.mention_only`
  against both lists
- If any slug is unrecognized: **halt**, report the unrecognized slugs, suggest
  the closest valid match for each, and ask the user to correct `outline/workshop-config.yaml`
  before proceeding
- If `topics.include` is absent: treat all `####` slugs not in `exclude` or
  `mention_only` as candidates

### Step 2: Compute Time Budget

- Read break durations from config; apply defaults if absent:
  `morning: 30, lunch: 60, afternoon: 30`
- If `event.hours_per_day` ≤ 4: set `lunch = 0` regardless of config value
- `daily_breaks = morning + lunch + afternoon`
- `usable_per_day = (hours_per_day × 60) − daily_breaks`
- `total_usable_minutes = usable_per_day × days`
- Record this calculation; it will appear verbatim in `outline/plan.md`

Default episode duration estimates (adjust in step 3 based on entry requirements):
- Concept episode (primarily lecture/discussion): 45 min teaching + 15 min exercises = 60 min
- Applied episode (hands-on practice): 30 min teaching + 30 min exercises = 60 min
- Infer episode type from content: episodes covering "how things work" are concept;
  episodes covering "how to do X" or including code/tool interaction are applied

### Step 3: Apply Entry Requirements

For each value in `entry_requirements.assumed`:
- Identify any candidate `####` episode whose *primary purpose* is teaching that
  skill → demote to `candidate: mention-only`
- Identify any candidate `####` episode that *builds on* that skill → reduce its
  time estimate by ~25% and flag removal of setup scaffolding in the episode brief

For each value in `entry_requirements.not_assumed`:
- Validate against the controlled vocabulary in `workshop-config-schema.md`
- If unrecognized: **halt**, report the term, list the valid vocabulary, ask for correction
- Identify related episodes → increase their time estimate; add a setup-time note
  to be recorded in `outline/plan.md`

Record all entry-requirement-driven changes (demotions, time adjustments, setup flags)
in a log — this becomes the "Entry Requirements" section of `outline/plan.md`.

### Step 4: Apply Config Selections

Starting from the validated candidate list (step 1a), modified by step 3:
- Every slug in `topics.exclude` (including all `####` slugs under any `###` section
  slug in that list) → `candidate: cut` (reason: `explicitly-excluded`)
- Every slug in `topics.mention_only` → `candidate: mention-only`
- Remaining candidates carry their step-3 status into step 5

### Step 5: Apply Stability Filter to Remaining Candidates

For candidates not already forced to `include` or `mention-only` by config:
- `cutting-edge` topics → `candidate: mention-only` (reason: `stability-tier`)
- `stabilizing` topics → `candidate: include`
- `maturing` topics → `candidate: include-concept-only`

To determine stability tier, cross-reference the Stability Map in `topic-inventory.md`
(lines 33–61). Topics not explicitly listed in the Stability Map default to `maturing`.

### Step 6: Apply Backward Design

**See `plugin/skills/carpentries-lesson-design.md` Section 1 for the full backwards
design rationale.** Include only episodes whose objectives trace forward to a terminal
outcome; cut content that is "interesting but not linked" to the workshop goal.

**If `workshop_type: genAI`** (apply in addition to standard backwards design):
- Terminal outcomes must include output verification and critical evaluation, not just
  task completion. "Participants will use AI to write X" is not a sufficient terminal
  outcome. "Participants will use AI to write X AND verify the output is correct using Y
  method" is. See `genai-teaching-reference.md` Section 6.
- Every selected episode must have at least one objective at the Evaluate or Analyze
  level of Bloom's Revised Taxonomy. Check against `plugin/skills/blooms-verbs.md`.
- If `workshop_type: traditional` or absent: skip genAI backward design criteria entirely.

Establish the workshop goal:
- If `event.purpose.summary` is present: use it as the goal verbatim
- If absent: use the generic question "What should participants be able to *do* at
  the end of this event, given the stated audience level?"

Before selecting episodes, apply `event.purpose.out_of_scope` if present:
- Read the `out_of_scope` description semantically
- Any remaining candidate episode whose content falls within that description →
  `candidate: cut` with reason `scope-part-2`
- Record these cuts separately in `cut-topics.md` so the cut list is self-documenting
  for series planning

If `event.purpose.series_context` is present: note it in `outline/plan.md` under
Event Parameters so facilitators understand the broader series framing.

Then select from the remaining candidate pool:
- Select episodes that serve the established goal within the total usable time budget
- Prioritize: `stabilizing` > `maturing` > `cutting-edge`
- Prioritize: episodes with hands-on applicability for `beginner` audiences; add
  conceptual depth for `intermediate`; for `mixed`, select at beginner level and
  note intermediate extensions in episode `description`
- If the selected episodes still exceed the time budget after scope cuts: drop
  lowest-priority candidates first (cutting-edge, then maturing, then stabilizing);
  record reason as `time-budget` in cut topics

### Step 7: Build Prerequisite Chain

**Apply the concept map approach from `plugin/skills/carpentries-lesson-design.md`
Section 2:** mentally map concept nodes and edges across selected episodes to surface
hidden prerequisites before sequencing. An episode covering more than 5–7 distinct
concepts is a split candidate; flag it.

For each selected episode, identify what prerequisite knowledge it assumes:
- Is that prerequisite another selected episode? → record the dependency
- Is it an entry requirement in `entry_requirements.assumed`? → record as satisfied
- Is it neither? → flag as a prerequisite gap in `outline/plan.md` under
  "Sequencing Conflicts"; **do not silently reorder or add episodes to patch the gap**

The prerequisite chain must have no unresolved gaps. Every gap must be explicitly
named.

### Step 8: Sequence Episodes Into Days

Arrange selected episodes into a day-by-day schedule:
- Each day must have a coherent arc: **opening concept → applied practice → synthesis**
- No day should be a flat list of unrelated topics
- Morning slots favour concept-heavy episodes; afternoon slots favour applied/hands-on
- Flag any sequencing conflict explicitly in `outline/plan.md` — do not silently resolve

### Step 9: Capstone (if `event.capstone: true`)

- Determine the capstone scope from the selected episodes: what integrated task would
  require learners to apply the full set of skills taught?
- Identify which selected episodes are required for the capstone
- Verify all capstone prerequisite threads are present in the selected episode set
- If any thread is missing: flag explicitly in `outline/plan.md`; do not silently
  add extra episodes to compensate

### Step 10: Write Output Files

Create the `outline/` directory if it does not exist. If it already exists,
overwrite its contents — do not merge with prior output.

Write the following files (see Section 4 for full specifications):
- `outline/plan.md`
- `outline/episodes/NN-<label>.md` — one file per selected episode, zero-padded
- `outline/cut-topics.md`

After writing, confirm to the user:

```
Outline written to outline/

  outline/plan.md              — day-by-day schedule and metadata
  outline/cut-topics.md        — [N] cut topics with reasons
  outline/episodes/            — [N] episode briefs

Review the episode briefs in outline/episodes/ and iterate as needed.
When the outline is finalised, invoke /swc-repo-scaffold to generate the lesson repo.
```

---

## Section 4 — Output File Specifications

### `outline/plan.md`

Must contain the following sections in order:

**0. Quick-View Schedule**
A grid table with columns for each day (labelled with day number and arc theme) and
rows for each time slot from 09:00 to end. Assume a 09:00 start. Apply Option A
break placement: morning break falls after the first morning episode, regardless
of episode length.

- Days with 45-min morning episodes: break at 09:45, end ~12:30 with buffer noted
- Days with 60-min morning episodes: break at 10:00, end ~13:00
- Use ☕ for break rows; italicise break and buffer rows
- Episode titles in the grid should be short (≤5 words); full titles appear in the
  detailed schedule table below

**1. Event Parameters**
- Days, hours/day, audience level, capstone flag
- Topic inventory path used
- **If `workshop_type: genAI`:** include the following two lines verbatim:
  `workshop_type: genAI — exercises use acceptance criteria; see genai-teaching-reference.md Section 2`
  `Content shelf life: tool-specific details (model names, API endpoints, pricing) should be reviewed before each delivery — see genai-teaching-reference.md Section 5`
- **If `workshop_type: traditional` or absent:** omit the workshop_type lines entirely.

**2. Entry Requirements**
- Assumed skills and which episodes were affected (demoted or time-adjusted)
- Not-assumed skills and which episodes received setup-time flags
- (Omit this section if `entry_requirements` is empty in config)

**3. Time Budget**
- Verbatim calculation: `(hours_per_day × 60) − daily_breaks = usable_per_day`
- Break values used (with note if defaults were applied)
- Total usable minutes
- Minutes allocated to selected episodes
- Minutes remaining (buffer)

**4. Day-by-Day Schedule**
Table format:

| Day | Slot | Episode | Duration | File |
|---|---|---|---|---|
| 1 | Morning | How LLMs Actually Work | 60 min | [01-how-llms-actually-work.md](episodes/01-how-llms-actually-work.md) |

**5. Prerequisite Chain**
Ordered list of all prerequisite dependencies across selected episodes.
Flag any gap with: `⚠ GAP: [episode] requires [prerequisite] which is not in the schedule`

**6. Sequencing Conflicts** (omit section if none)
Explicit description of any conflict found in step 8.

**7. Capstone** (omit section if `capstone: false`)
- Scope description
- Required thread list (episode titles)
- Any missing threads flagged with ⚠

### `outline/cut-topics.md`

Table listing every `####` topic from the inventory that was NOT selected:

| Topic | Slug | Reason | Stability Tier | Could be added if... |
|---|---|---|---|---|
| Knowing when to stop | knowing-when-to-stop | explicitly-excluded | stabilizing | Added to exclude list by config |

Valid reason values:
- `time-budget` — did not fit within available time
- `audience-level` — not appropriate for stated audience
- `stability-tier` — cutting-edge; relegated to mention-only
- `explicitly-excluded` — listed in `topics.exclude` in config
- `entry-requirement` — primary purpose is teaching an assumed skill
- `prerequisite-missing` — prerequisite not in schedule and not an entry requirement
- `sequencing-conflict` — could not be placed in a coherent arc
- `scope-part-2` — content falls within `event.purpose.out_of_scope`; belongs to a later event

**Every `####` topic not in the schedule must appear in this table.** No exceptions.

### Episode Brief Files (`outline/episodes/NN-<label>.md`)

- Filename: `NN-<label>.md` where `NN` is a zero-padded two-digit sequence number
  matching the episode's position in the schedule (01, 02, 03 ...)
- Content: follows `episode-brief-schema.md` exactly
- `objectives`: each item must open with an action verb from
  `plugin/skills/blooms-verbs.md`; do NOT use: understand, know, learn, appreciate,
  be aware of, become familiar with, gain knowledge of, be exposed to
- `questions`: 2–3 priming questions that activate prior knowledge and
  frame what learners will be able to do; questions must NOT be answerable
  before completing the episode (see carpentries-lesson-design.md Section 4)
- `keypoints`: 2–4 concrete takeaways stated as things the learner now knows
  or can do — not restatements of the objectives
- Time allocation: apply the pacing guidance in `carpentries-lesson-design.md`
  Section 6; leave a ~5 min buffer within the slot; flag any episode with
  options.exercises < 10 min as under-scoped
- **If `workshop_type: genAI`** (apply to every episode brief in addition to the above):
  - `description` must include a sentence stating the acceptance criteria learners will
    use to evaluate their output (e.g. "Learners verify their function by running it
    against a test DataFrame with missing values"). See `genai-teaching-reference.md`
    Section 2.
  - `options.objectives` must include at least one item at the Evaluate or Analyze level
    of Bloom's taxonomy (e.g. "Evaluate whether…", "Analyse the difference between…",
    "Critique a prompt for…"). See `genai-teaching-reference.md` Section 6.
  - `options.questions` should use the Workflow Contrast pattern: open with the workflow
    the learner currently uses, then frame the episode as a shift in that workflow. See
    `genai-teaching-reference.md` Section 7.
  - If `workshop_type: traditional` or absent: skip these genAI episode brief criteria.

---

## Section 5 — Constraints and Edge Cases

- **Mandatory inclusions exceed time budget:** Halt before writing any files.
  Report which included topics cannot fit given the time budget. Ask the user to
  either shorten the include list, increase `hours_per_day`, or increase `days`
  before proceeding.

- **Unrecognized slug in config:** Halt before writing any files. Report each
  unrecognized slug with the closest valid match derived from the current inventory.
  Ask the user to correct `outline/workshop-config.yaml`.

- **Unrecognized entry requirement value:** Halt before writing any files. Report
  the unrecognized term and list the full controlled vocabulary from
  `workshop-config-schema.md`.

- **Prerequisite gap:** Do NOT silently reorder episodes or add extra episodes.
  Flag the gap explicitly in `outline/plan.md` under "Prerequisite Chain" and
  proceed with writing all other output.

- **Cutting-edge topic in `topics.include`:** Include it. Label it
  `stability_tier: cutting-edge` in the episode brief. Add a note in `outline/plan.md`
  that this topic is explicitly included despite its stability tier.

- **`mixed` audience:** Select topics and write objectives at beginner level.
  Note intermediate extensions in the episode brief `description` field.

- **`outline/` already exists:** Overwrite all files. Do not merge or append.

- **`topics.include` absent from config:** Treat all `####` slugs not in `exclude`
  or `mention_only` as candidates; stability filter (step 5) then narrows the pool.
