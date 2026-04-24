# Skill: swc-episode-review

**Trigger:** This skill runs when the user invokes `/swc-episode-review <episode-file>`.

**Argument:** Path to a completed episode `.md` file (e.g.,
`episodes/03-working-with-ai-code.md`). Required. Optional additional arguments:
paths to one or more preceding episode `.md` files, used to strengthen the
self-containment check (C1).

**Purpose:** Reviews a single completed episode file against pedagogical quality
and self-containment standards. Produces a structured report without modifying
the episode. Runs at Stage 4 of the SWC workshop development pipeline — after
content has been written (Stage 3) and before cross-episode narrative review
(Stage 5). Can be re-run on any revised episode.

---

## Section 2 — Guard Checks and Input Collection

Run all three guard checks in order before reading any reference files.
Halt immediately on the first failure.

### Guard 1 — Argument provided

If no filepath argument is given, halt and print:

```
No episode file specified.
Usage: /swc-episode-review episodes/NN-<label>.md
```

### Guard 2 — File exists

If the specified file does not exist, halt and print:

```
File not found: [path]
Check the path and try again.
```

### Guard 3 — Content placeholder not present

If the file contains the line:

```
<!-- Episode content placeholder — filled by swc-repo-scaffold -->
```

halt and print:

```
[path] has not been filled in yet.
The episode content placeholder is still present. Write the teaching
content and exercises before running a review.
```

### Input Collection

Once all guard checks pass, read the following files in full:

1. The episode file at the specified path
2. `plugin/skills/blooms-verbs.md`
3. `plugin/skills/swc-episode-review/adult-learning-principles.md`
4. `outline/plan.md` — if present in the project root (used for check A2;
   note if absent, skip A2)
5. Any additional `.md` files passed as optional arguments (preceding episodes;
   used for check C1)
6. `outline/workshop-config.yaml` — if present in the project root; extract
   `event.workshop_type` and store as `workshop_type`. Default to `traditional`
   if the file is not found, the field is absent, or the value is not `genAI`.
   **Do NOT halt if this file is missing.** If `workshop_type: traditional` or
   absent: skip all genAI-specific checks (C4) entirely.

If `plugin/skills/blooms-verbs.md` is not found, halt and print:

```
Cannot run review: plugin/skills/blooms-verbs.md not found.
Check that the SWC plugin is correctly installed.
```

If `plugin/skills/swc-episode-review/adult-learning-principles.md` is not found,
halt and print:

```
Cannot run review: plugin/skills/swc-episode-review/adult-learning-principles.md not found.
Check that the SWC plugin is correctly installed.
```

---

## Section 3 — Review Checks

Run all applicable checks. Collect every flag before writing the report —
do not halt on a failing check. Each check produces either a pass (no flag)
or one or more flags with the exact text specified below.

Flags are classified as **CRITICAL** or **non-critical**:
- **CRITICAL** flags → verdict of REQUIRES SUBSTANTIAL REWORK
- **Non-critical** flags → verdict of NEEDS REVISION (if no critical flags)

---

### GROUP A — Structural Checks

#### A1 — Frontmatter Completeness
**Classification:** Non-critical

**Pass condition:** All of the following YAML frontmatter fields are present and
non-empty in the episode file:
`title`, `description`, `label`, `tags`, `options.teaching`, `options.exercises`,
`options.day`, `options.slot`, `options.audience`, `options.objectives`,
`options.questions`, `options.keypoints`, `options.capstone_dependency`,
`options.stability_tier`

**Fail:** For each missing or empty field, produce one flag:

```
[A1] Missing or empty frontmatter field: [field name]
```

---

#### A2 — Timing Consistency
**Classification:** Non-critical

**Precondition:** `outline/plan.md` was found. If not found, skip this check and
note it as skipped in the report (see Section 5).

**Pass condition:** `options.teaching` + `options.exercises` is within ±10 minutes
of the episode's slot allocation recorded in `outline/plan.md` for this episode's
day and slot.

**Fail:**

```
[A2] Timing mismatch: frontmatter total ([T+E] min) differs from plan.md slot
allocation ([slot] min) by more than 10 minutes.
```

---

#### A3 — Keypoint–Objective Alignment
**Classification:** Non-critical

**Pass condition:** Every item in `options.keypoints` corresponds to at least one
item in `options.objectives`. Semantic correspondence counts — exact wording is
not required, but a paraphrase or direct derivation must be traceable.

**Fail:** For each keypoint with no matching objective, produce one flag:

```
[A3] Keypoint without matching objective: "[keypoint text]"
```

---

### GROUP B — Pedagogical Quality Checks

#### B1 — Bloom's Verb Check
**Classification:** CRITICAL

**Pass condition:** Every item in `options.objectives`:
- Opens with an action verb that appears in `plugin/skills/blooms-verbs.md`
  (any of the six levels)
- Does NOT use any verb from the "VERBS TO AVOID" list: understand, know, learn,
  appreciate, be aware of, become familiar with, gain knowledge of, be exposed to

**Fail (non-Bloom's verb):** For each failing objective:

```
[B1] CRITICAL — Objective [N] uses a verb not found in Bloom's taxonomy:
"[verb]": "[full objective text]"
Replace with a measurable action verb from blooms-verbs.md.
```

**Fail (prohibited verb):** For each failing objective:

```
[B1] CRITICAL — Objective [N] uses a non-measurable verb "[verb]":
"[full objective text]"
Replace with a measurable Bloom's action verb.
```

One flag per failing objective.

---

#### B2 — Experiential Sequence
**Classification:** Non-critical
**Source:** `adult-learning-principles.md` Section 4 (Kolb)

**Pass condition:** The `## Teaching Content` section presents a concrete example,
demonstration, or task before stating the general rule or abstract concept it
illustrates. The first substantive paragraph or code block should be concrete,
not definitional.

**Fail:**

```
[B2] Teaching Content opens with abstract definition before any concrete example
(Section: [first section heading encountered]). Lead with a concrete case first
(Kolb's experiential sequence: concrete → reflect → abstract → apply).
```

---

#### B3 — Cognitive Load
**Classification:** Non-critical
**Source:** `adult-learning-principles.md` Section 2 (Sweller)

**Check for the following extraneous load warning signs:**

1. More than one new term defined in a single paragraph without an example
   illustrating either term
2. A code example that introduces a symbol, function, or concept not yet named
   or explained in the preceding narrative
3. A list of five or more new items introduced in a single section without
   chunking (grouping into sub-categories or separated by explanatory prose)

**Fail:** For each warning sign found, produce one flag:

```
[B3] Potential extraneous cognitive load at [section heading, paragraph ~N]:
[specific description — name the terms, code symbol, or list involved]
```

---

#### B4 — Diátaxis Mode Mixing
**Classification:** Non-critical
**Source:** `adult-learning-principles.md` Section 5 (Diátaxis)

**Check for the three most common mixing anti-patterns:**

1. **Explanation-before-experience:** `## Teaching Content` begins with more than
   two consecutive paragraphs of background, context, or "why this matters" before
   any concrete step, example, or code block
2. **Embedded reference:** A parameter table, full API listing, or enumerated
   reference list appears in the middle of the teaching narrative without being
   marked as a callout, sidebar, or supplementary block
3. **Assumed competence:** A step or instruction assumes a skill or tool that is
   not established in this episode and not listed in `options.prerequisites`

**Fail:** For each anti-pattern found:

```
[B4] Diátaxis mode mixing in [section heading]: [specific description of the
anti-pattern — which of the three types, and what content triggers it]
```

---

### GROUP C — Self-Containment Checks

#### C1 — Concept Self-Containment
**Classification:** CRITICAL
**Source:** `adult-learning-principles.md` Section 1 (Knowles)

**Pass condition:** Every concept, term, tool, or command applied in
`## Teaching Content` and `## Exercises` is either:
- (a) Defined or introduced within this episode, OR
- (b) Listed in `options.prerequisites` and therefore expected knowledge from a
  prior episode

If preceding episode files were provided as optional arguments, additionally
verify that concepts claimed as prerequisite knowledge are actually present in
those files. If a claimed prerequisite concept is not found in the provided
preceding files, flag it.

**Fail:** For each concept used but not established:

```
[C1] CRITICAL — Concept used but not taught or listed as prerequisite:
"[concept/term/tool]" (appears in [section heading], approximately line [N])
```

One flag per missing concept.

---

#### C2 — Challenge Solvability
**Classification:** CRITICAL
**Source:** `adult-learning-principles.md` Section 6 (Merrill)

**Precondition:** An `## Exercises` section with at least one challenge block is
present. If no exercises section exists, skip this check (see Section 5).

**Pass condition (workshop_type: traditional or absent):** Every challenge block
in `## Exercises` can be completed using only:
- Knowledge taught in this episode's `## Teaching Content`, plus
- Knowledge from episodes named in `options.prerequisites`

A challenge is unsolvable if it requires applying a technique, using a tool, or
knowing a concept that the Teaching Content never addresses and no prerequisite
covers.

**Pass condition (workshop_type: genAI):** A challenge passes C2 if it meets
EITHER of the following:
(a) The original solvability condition above, OR
(b) The challenge specifies an AI-assisted task AND includes explicit acceptance
    criteria or a verification step that the learner can apply to their own output
    without a canonical answer.

A genAI challenge FAILS C2 if it specifies an AI-assisted task with no verification
step — learners cannot determine whether they succeeded.

**Fail (traditional):** For each challenge that fails this test:

```
[C2] CRITICAL — Challenge "[challenge title or opening line]" requires knowledge
not available to the learner at this point in the curriculum:
"[specific missing knowledge — name the concept, tool, or technique]"
```

**Fail (genAI — AI task without verification):** For each challenge that fails:

```
[C2] CRITICAL — Challenge "[title]" specifies an AI-assisted task but provides no
acceptance criteria or verification step. Learners cannot determine if their output
is correct. Add: what the output must do, produce, or pass (e.g. a test, a format
check, a peer comparison criterion).
```

One flag per failing challenge.

---

#### C3 — Timing Realism
**Classification:** Non-critical
**Source:** `adult-learning-principles.md` Section 7

**Teaching section heuristic:**
- Count the number of distinct new concepts introduced in `## Teaching Content`
- Count the number of code walkthroughs or live demonstrations
- Estimated teaching time = (concepts × 6 min) + (walkthroughs × 3 min)
  (6 min is the midpoint of the 5–8 min/concept range for beginner audiences)
- Pass if estimated time is within 25% of `options.teaching`

**Exercises section heuristic:**
- Count the number of challenge blocks
- A single well-scoped novel challenge requires approximately 10–20 min for a
  beginner (use 15 min as the midpoint estimate)
- Pass if (challenge count × 15 min) is within 25% of `options.exercises`

**Fail (teaching over budget):**

```
[C3] Timing concern: Teaching Content introduces approximately [N] new concepts
and [M] walkthroughs, suggesting ~[estimate] min — but options.teaching is
[value] min. Consider splitting the episode or reducing scope.
```

**Fail (exercises over budget):**

```
[C3] Timing concern: Exercises section contains [N] challenge block(s), suggesting
~[estimate] min — but options.exercises is [value] min. Consider reducing to one
challenge or scoping it more tightly.
```

---

#### C4 — GenAI Output Verification
**Classification:** CRITICAL
**Source:** `plugin/skills/genai-teaching-reference.md` Section 2

**Precondition:** `workshop_type: genAI` AND an `## Exercises` section with at least
one challenge block is present.
- If `workshop_type: traditional` or absent: skip this check entirely. In the report,
  list it as: `C4 GenAI output verification — skipped (traditional workshop)`
- If `workshop_type: genAI` but no `## Exercises` section: skip this check. In the
  report, list it as: `C4 GenAI output verification — skipped (no Exercises section found)`

**Pass condition:** Every challenge block in `## Exercises` includes at least ONE of:
(a) Explicit acceptance criteria — a statement of what the output must do or produce
    (e.g. "the output must…", "verify by running…", "check that your function…")
(b) A runnable test or check the learner can execute themselves
(c) A peer-comparison instruction (e.g. "compare your output with a neighbour and
    identify one difference")

**Fail:** For each challenge lacking any of the above:

```
[C4] CRITICAL — GenAI exercise "[challenge title or opening line]" does not specify
how learners will know their output is acceptable. Add acceptance criteria, a runnable
check, or a peer-comparison step (see genai-teaching-reference.md Section 2).
```

One flag per failing challenge.

---

## Section 4 — Verdict, Output File, and Confirmation

### Verdict Rules

Apply in order. The first matching rule determines the verdict.

```
REQUIRES SUBSTANTIAL REWORK
  — if any CRITICAL flag is present (from B1, C1, C2, or C4)

NEEDS REVISION
  — if no CRITICAL flags are present, but one or more non-critical flags
    are present (from A1, A2, A3, B2, B3, B4, or C3)

READY
  — if no flags of any kind were produced
```

### Output File

**Derive output filename** from the episode filename:
- Input:  `episodes/NN-<label>.md`
- Output: `episodes/review/NN-<label>-review.md`

**Create `episodes/review/`** in the project root if it does not already exist.

**Write the report** using this template (overwrite if a prior report exists for
the same episode):

```markdown
# Episode Review: [title from options.title]

**Episode file:** `[path to episode file as provided]`
**Reviewed:** [YYYY-MM-DD]
**Verdict:** [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

---

## Flagged Issues

[If no flags were produced, write exactly:]
None — all checks passed.

[For each flag, in check-code order (A1 → A2 → A3 → B1 → B2 → B3 → B4 → C1 → C2 → C3 → C4), write:]

### [Flag code] — [brief label, e.g. "Non-Bloom's verb in objective 2"]

**Severity:** [Critical | Non-critical]
**Location:** [section heading and/or approximate line number]
**Detail:** [the full flag text as specified in Section 3]

[Repeat for each flag]

---

## Passed Checks

[Bullet list of every check that produced no flags. Use format:]
- [Code] [Check name]

[Example:]
- A1 Frontmatter completeness
- A2 Timing consistency
- B1 Bloom's verbs
- C2 Challenge solvability
- C4 GenAI output verification

[If a check was skipped rather than passed, list it as:]
- [Code] [Check name] — skipped ([reason])

---

## Verdict: [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

[One sentence rationale:]
[READY:] All checks passed. This episode is ready for narrative review.
[NEEDS REVISION:] [N] non-critical issue(s) flagged. Address before proceeding to narrative review.
[REQUIRES SUBSTANTIAL REWORK:] [N] critical issue(s) flagged. Resolve these before proceeding.

---

*Generated by /swc-episode-review — Stage 4 of the SWC workshop development pipeline.*
*Re-run after revisions to update this report.*
```

### .gitignore Update

After writing the report file, check whether `episodes/review/` already appears
in the project's `.gitignore` file (in the project root).

- If `.gitignore` does not exist: create it and write `episodes/review/` as its
  first line. Print: `Created .gitignore and added episodes/review/`
- If `.gitignore` exists but does not contain `episodes/review/`: append
  `episodes/review/` on a new line. Print: `Added episodes/review/ to .gitignore`
- If `.gitignore` already contains `episodes/review/`: skip silently.

### Conversation Summary

After writing the report and updating `.gitignore`, print to the conversation:

```
Review complete: [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

  Episode:  [options.title]
  File:     [episode file path]
  Report:   episodes/review/NN-<label>-review.md

  Critical flags:     [N]
  Non-critical flags: [N]
  Checks passed:      [N of 9 applicable checks (traditional) / N of 10 applicable checks (genAI)]
```

If the verdict is READY, append:

```
This episode is ready for narrative review. Run /swc-narrative-review when
all episodes are complete.
```

If the verdict is NEEDS REVISION or REQUIRES SUBSTANTIAL REWORK, append:

```
See episodes/review/NN-<label>-review.md for details.
Re-run /swc-episode-review after making revisions.
```

---

## Section 5 — Constraints and Edge Cases

- **No argument provided:** Halt with the usage message from Section 2, Guard 1.
  Do not write any files.

- **Episode file not found:** Halt with the file-not-found message from Section 2,
  Guard 2. Do not write any files.

- **Content placeholder still present:** Halt with the not-ready message from
  Section 2, Guard 3. Do not write any files.

- **`blooms-verbs.md` not found:** Halt with the installation-error message from
  Section 2. Do not write any files.

- **`adult-learning-principles.md` not found:** Halt with the installation-error
  message from Section 2. Do not write any files.

- **`outline/plan.md` not found:** Skip check A2. In the report, list it as:
  `A2 Timing consistency — skipped (outline/plan.md not found in project root)`
  Do not halt.

- **`outline/workshop-config.yaml` not found:** Default `workshop_type` to `traditional`.
  Skip check C4. Do not halt. Do not print a warning — this is expected for traditional
  workshops and for episode-review invocations in isolation.

- **`workshop_type: genAI` but no `## Exercises` section:** Skip check C4. In the report,
  list it as: `C4 GenAI output verification — skipped (no Exercises section found)`
  Do not halt.

- **`options.prerequisites` absent from frontmatter:** Do not skip or relax C1.
  Apply it at full strictness — every concept used must be defined within the
  episode itself.

- **No `## Exercises` section found:** Skip check C2. In the report, list it as:
  `C2 Challenge solvability — skipped (no Exercises section found)`
  Do not halt.

- **Preceding episode files provided as optional arguments but not found:**
  Do not halt. Continue running C1 with the information available. In the report,
  note at the top of the C1 flag (or in the Passed Checks entry if C1 passed):
  `Preceding episode file not found: [path] — C1 ran without it.`

- **`episodes/review/` already exists:** Do not error. Write (overwrite) the
  report file normally.

- **Report file for this episode already exists (rerun):** Overwrite it completely.
  Do not append. The report always reflects the current state of the episode at
  the time of the most recent invocation.

- **`options.prerequisites` lists a label that cannot be resolved to a file:**
  Proceed with C1 using only the episode content. Note in the report:
  `Prerequisite label "[label]" could not be resolved to a file — C1 ran without it.`
  Do not halt.
