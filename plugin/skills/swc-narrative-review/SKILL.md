# Skill: swc-narrative-review

**Trigger:** `/swc-narrative-review` (no arguments)

**Purpose:** Reads all episode files in a completed workshop together and checks
for cross-episode coherence problems that single-episode review cannot detect:
inconsistent terminology, broken callbacks and foreshadowing, prerequisite labels
that match no episode in the schedule, and day arcs where cognitive demand
decreases across a day. Produces a single workshop-level report without modifying
any episode file.

**Position in pipeline:** Stage 5 — after all episodes have draft content and
individual episode review (Stage 4) is complete, before equity and accessibility
review (Stages 6–7).

---

## Section 2 — Guard Checks and Input Collection

Run all three guard checks in order before reading any episode files.
Halt immediately on the first failure.

### Guard 1 — Episodes directory exists and has content

Check that the directory `outline/episodes/` exists in the project root and
contains at least one `.md` file.

If the directory does not exist or contains no `.md` files, halt and print:

```
No episodes found.
Expected: outline/episodes/ with at least one .md file.
Write episode content before running narrative review.
```

### Guard 2 — plan.md exists

Check that `outline/plan.md` exists in the project root.

If not found, halt and print:

```
outline/plan.md not found.
This file is required for day arc analysis.
Run /swc-event-orchestrator first, or restore plan.md before running narrative review.
```

### Guard 3 — No episode has a content placeholder

Scan every `.md` file in `outline/episodes/` for the line:

```
<!-- Episode content placeholder — filled by swc-repo-scaffold -->
```

If any file contains this line, halt and print:

```
One or more episodes have not been filled in yet:
  [list each file path that contains the placeholder, one per line]
Write teaching content for all episodes before running narrative review.
```

### Input Collection

Once all guard checks pass, read the following files in full:

1. Every `.md` file in `outline/episodes/` — collect the full set for cross-episode
   analysis
2. `outline/plan.md` — used to determine day assignments and slot ordering for D1
3. `workshop-personas.md` in the project root — if present, used to inform T1
   terminology scope; if not found, note it in the report and proceed without it

If `plugin/skills/blooms-verbs.md` is not found (needed for D1 Bloom's level
lookup), halt and print:

```
Cannot run review: plugin/skills/blooms-verbs.md not found.
Check that the SWC plugin is correctly installed.
```

---

## Section 3 — Review Checks

Run all applicable checks. Collect every flag before writing the report —
do not halt on a failing check. Each check produces either a pass (no flag)
or one or more flags with the exact text specified below.

Flags are classified as **CRITICAL** or **non-critical**:
- **CRITICAL** flags → verdict of REQUIRES SUBSTANTIAL REWORK
- **Non-critical** flags → verdict of NEEDS REVISION (if no CRITICAL flags)

---

### GROUP T — Terminology Checks

#### T1 — Terminology Inconsistency
**Classification:** Non-critical

Scan all episode files for domain terms that are explicitly defined in at least one
episode (indicated by phrases such as "A **[term]** is …", "we define [term] as …",
or a dedicated heading or callout). For each such defined term, check that all
other episodes use the term in a way consistent with that definition.

If `workshop-personas.md` is present, also check that any domain vocabulary listed
there is used consistently across episodes.

**Pass condition:** Every defined term is used with a consistent meaning across all
episodes.

**Fail:** For each term found to be used inconsistently across episodes, produce
one flag:

```
[T1] Terminology inconsistency: "[term]"
  Defined in [label-A] ("[title-A]") as: "[definition excerpt from episode A]"
  Used differently in [label-B] ("[title-B]"): "[conflicting usage excerpt from episode B]"
  Suggestion: Standardize the definition in the earliest episode and use it
  consistently; add a callout or glossary note where clarification would help.
```

---

#### T2 — Term Used Before Introduction
**Classification:** Non-critical

Establish episode sequence by sorting all episodes first by `options.day`
(ascending), then by `options.slot` (morning before afternoon).

For each domain term that is introduced (first defined, as in T1) in episode N
at position P in the sorted sequence, check whether that term appears in the body
of any episode M at position Q < P, where episode M does not list a label that
introduces the term in `options.prerequisites`.

**Pass condition:** Every domain term is either defined in the first episode that
uses it, or all episodes that use the term before it is introduced list an
appropriate prerequisite that covers it.

**Fail:** For each term used before its introduction without a prerequisite
covering it, produce one flag:

```
[T2] Term used before introduction: "[term]"
  Used in: [label-A] ("[title-A]") — Day [X], [slot]
  Not introduced until: [label-B] ("[title-B]") — Day [Y], [slot]
  Suggestion: Introduce "[term]" briefly in [label-A], or add [label-B]
  as a prerequisite in [label-A] only if learners are expected to have prior
  knowledge of it.
```

---

### GROUP C — Cross-Episode Structure Checks

#### C1 — Callback/Foreshadowing Validity
**Classification:** Non-critical

Scan the body of each episode for phrases that explicitly reference other episodes
or their content, including but not limited to:

- "as we saw in …"
- "recall from …"
- "building on [concept from earlier] …"
- "we will cover [X] in a later episode"
- "we will return to …"
- "introduced in [episode/concept] …"

For each such reference, verify that the referenced concept, technique, or tool is
actually present in the indicated episode (or in at least one episode at the
indicated position — prior or later — in the sequence).

**Pass condition:** Every explicit cross-episode reference can be verified against
the actual content of the referenced episode.

**Fail:** For each reference that cannot be verified, produce one flag:

```
[C1] Cross-episode reference cannot be verified:
  Episode [label] ("[title]") contains: "[quoted reference phrase]"
  The concept "[referenced concept or topic]" does not appear to be covered
  in any [prior | later] episode in the schedule.
  Suggestion: Ensure the concept is present in the referenced episode, update
  the reference text to match what is actually covered, or remove the reference
  if the episode was cut.
```

---

#### C2 — Prerequisite Label Validation
**Classification:** CRITICAL

For each episode, read `options.prerequisites`. Each entry is a label string.
Collect the set of all episode labels present in `outline/episodes/` (from each
file's `label` frontmatter field).

**Pass condition:** Every label listed in `options.prerequisites` for any episode
matches the `label` field of at least one other episode in `outline/episodes/`.

**Fail:** For each prerequisite label that does not match any episode label,
produce one flag:

```
[C2] CRITICAL — Prerequisite label not found in schedule:
  Episode [label] ("[title]") lists prerequisite "[missing-label]"
  No episode with label "[missing-label]" was found in outline/episodes/.
  Suggestion: Add the missing episode to the schedule, correct the label to
  match an existing episode, or remove the prerequisite if it is no longer
  needed.
```

---

### GROUP D — Day Arc Checks

#### D1 — Day Arc Coherence
**Classification:** Non-critical

**Precondition:** At least two episodes share the same `options.day` value. If
every day has exactly one episode, skip this check entirely (see Section 5).

For each day that has two or more episodes, order the episodes by slot
(morning before afternoon). Apply the following two sub-checks:

**Sub-check D1a — Bloom's level arc:**
Assign each episode its highest Bloom's taxonomy level across all objectives in
`options.objectives`. Use `plugin/skills/blooms-verbs.md` to map verbs to levels:
Remember(1) < Understand(2) < Apply(3) < Analyze(4) < Evaluate(5) < Create(6).

The day arc is incoherent if the Bloom's level of a later slot is lower than the
Bloom's level of an earlier slot in the same day.

**Fail:**

```
[D1] Day arc concern — Day [N] (Bloom's level regression):
  [morning-label] ("[morning-title]") reaches level [X] ("[highest verb]")
  [afternoon-label] ("[afternoon-title]") only reaches level [Y] ("[highest verb]")
  A coherent day arc should progress from lower to higher cognitive demand.
  Suggestion: Reorder the episodes, or revise objectives so the arc builds
  across the day.
```

**Sub-check D1b — Intra-day forward prerequisite:**
Check whether any episode within a day lists another episode from the same day as
a prerequisite, where the listed prerequisite appears later in that day's slot
sequence.

**Fail:**

```
[D1] Day arc concern — Day [N] (forward prerequisite within day):
  [label-A] ("[title-A]") at [slot] lists prerequisite "[label-B]",
  but "[label-B]" ("[title-B]") appears later that day ([slot-B]).
  Suggestion: Reorder the episodes, or remove the intra-day prerequisite if
  [label-A] can stand alone.
```

---

## Section 4 — Confirmation, Verdict, and Output File

### Confirmation Prompt

After running all checks and before writing any file, print:

```
Narrative review complete. Ready to write:
  Output: outline/narrative-review.md
  Episodes reviewed: [N]
  Flags found: [total count] ([critical count] critical, [non-critical count] non-critical)

Proceed? (yes/no)
```

If the user replies **no**, print `Narrative review cancelled. No files written.`
and halt. Do not write any files.

### Verdict Rules

Apply in order. The first matching rule determines the verdict.

```
REQUIRES SUBSTANTIAL REWORK
  — if any CRITICAL flag is present (from C2)

NEEDS REVISION
  — if no CRITICAL flags are present, but one or more non-critical flags
    are present (from T1, T2, C1, or D1)

READY
  — if no flags of any kind were produced
```

### Output File

**Path:** `outline/narrative-review.md` in the project root.

**Write the report** using this template (overwrite if a prior report exists):

```markdown
# Narrative Review

**Workshop:** [workshop title from outline/plan.md, or "Unknown" if not parseable]
**Reviewed:** [YYYY-MM-DD]
**Episodes reviewed:** [N]
**Verdict:** [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

[If workshop-personas.md was not found, add:]
**Note:** workshop-personas.md was not found. Persona-scoped terminology checks
were not applied.

---

## Flagged Issues

[If no flags were produced, write exactly:]
None — all checks passed.

[For each flag, in check-code order (T1 → T2 → C1 → C2 → D1), write:]

### [Flag code] — [brief label, e.g. "Terminology inconsistency: 'workflow'"]

**Severity:** [Critical | Non-critical]
**Episodes involved:** [comma-separated list of episode labels]
**Detail:**
[the full flag text as specified in Section 3]

[Repeat for each flag]

---

## Passed Checks

[Bullet list of every check that produced no flags. Use format:]
- [Code] [Check name]

[If a check was skipped, list as:]
- [Code] [Check name] — skipped ([reason])

---

## Verdict: [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

[One sentence rationale:]
[READY:] All checks passed. This workshop is ready for equity review.
[NEEDS REVISION:] [N] non-critical issue(s) flagged. Address before proceeding
to equity review.
[REQUIRES SUBSTANTIAL REWORK:] [N] critical issue(s) flagged. Resolve these
before proceeding.

---

*Generated by /swc-narrative-review — Stage 5 of the SWC workshop development pipeline.*
*Re-run after revisions to update this report.*
```

### Conversation Summary

After writing the report, print to the conversation:

```
Narrative review complete: [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

  Episodes reviewed: [N]
  Report:            outline/narrative-review.md

  Critical flags:     [N]
  Non-critical flags: [N]
  Checks passed:      [N of applicable checks]
```

If the verdict is READY, append:

```
This workshop is ready for equity review. Run /swc-equity-review to continue.
```

If the verdict is NEEDS REVISION or REQUIRES SUBSTANTIAL REWORK, append:

```
See outline/narrative-review.md for details.
Re-run /swc-narrative-review after making revisions.
```

---

## Section 5 — Constraints and Edge Cases

- **`outline/episodes/` missing or empty:** Halt with Guard 1 message. Do not
  write any files.

- **`outline/plan.md` not found:** Halt with Guard 2 message. Do not write any
  files.

- **One or more episodes contain the placeholder line:** Halt with Guard 3 message,
  listing every offending file. Do not write any files.

- **`plugin/skills/blooms-verbs.md` not found:** Halt with the installation-error
  message from Section 2. Do not write any files.

- **`workshop-personas.md` not found:** Note it in the report header. Skip
  persona-scoped parts of T1. Do not halt.

- **Fewer than 2 episodes total:** T2 cannot produce findings (no sequence to
  compare). List in the report as: `T2 Term used before introduction — skipped
  (fewer than 2 episodes in schedule)`. Do not halt.

- **All days have exactly one episode:** D1 cannot produce findings. List in the
  report as: `D1 Day arc coherence — skipped (no day has more than one episode)`.
  Do not halt.

- **`options.prerequisites` absent from a given episode's frontmatter:** C2
  produces no flags for that episode. Nothing to check; proceed.

- **`label` field missing from an episode's frontmatter:** Treat that episode as
  unable to be matched as a prerequisite target. Note in the report:
  `Episode [filename] has no label field — excluded from C2 prerequisite matching.`
  Continue; do not halt.

- **Bloom's verb from an objective not found in `blooms-verbs.md`:** D1a cannot
  assign a level for that objective. Use the lowest level found for the episode
  that can be mapped. If no objectives can be mapped, skip D1a for that day and
  note: `D1a skipped for Day [N]: could not map objectives in [label] to Bloom's levels.`

- **User answers "no" to confirmation prompt:** Print cancellation message and
  halt. Do not write any files.

- **`outline/narrative-review.md` already exists (rerun):** Overwrite it
  completely. Do not append. The report always reflects the current state of the
  workshop at the time of the most recent invocation.
