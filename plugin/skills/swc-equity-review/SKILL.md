# Skill: swc-equity-review

**Trigger:** `/swc-equity-review` (no arguments)

**Purpose:** Reads all episode files in a completed workshop together and checks
them against equity and inclusion standards: UW Title VI language requirements,
Carpentries Toolkit of Ideas guidance, and accessible language practices for
international audiences. Produces a single workshop-level equity review report
without modifying any episode file.

**Position in pipeline:** Stage 6 — after all episodes have draft content,
individual episode review (Stage 4), and narrative review (Stage 5) are complete,
before digital accessibility review (Stage 7).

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
Write episode content before running equity review.
```

### Guard 2 — No episode has a content placeholder

Scan every `.md` file in `outline/episodes/` for the line:

```
<!-- Episode content placeholder — filled by swc-repo-scaffold -->
```

If any file contains this line, halt and print:

```
One or more episodes have not been filled in yet:
  [list each file path that contains the placeholder, one per line]
Write teaching content for all episodes before running equity review.
```

### Guard 3 — Reference files are present

Check that all three of the following files exist relative to this skill's location:

- `plugin/skills/swc-equity-review/title-vi-reference.md`
- `plugin/skills/swc-equity-review/swc-pedagogy.md`
- `plugin/skills/swc-equity-review/uw-inclusive-language.md`

If any file is missing, halt and print:

```
Cannot run equity review: [missing filename] not found.
Check that the SWC plugin is correctly installed.
```

### Input Collection

Once all guard checks pass, read the following files in full:

1. Every `.md` file in `outline/episodes/` — collect the full set for cross-episode
   analysis
2. `plugin/skills/swc-equity-review/title-vi-reference.md` — criteria for L1 and R2
3. `plugin/skills/swc-equity-review/swc-pedagogy.md` — criteria for L2, L3, I1, I2, T1, T2
4. `plugin/skills/swc-equity-review/uw-inclusive-language.md` — criteria for L4;
   additional terms for L2 and L3
5. `workshop-personas.md` in the project root — if present, include named personas
   in R1 diversity check; if not found, note it in the report and proceed without it

---

## Section 3 — Review Checks

Run all applicable checks. Collect every flag before writing the report —
do not halt on a failing check. Each check produces either a pass (no flag)
or one or more flags with the exact text specified below.

Flags are classified as **CRITICAL** or **non-critical**:
- **CRITICAL** flags → verdict of REQUIRES SUBSTANTIAL REWORK
- **Non-critical** flags → verdict of NEEDS REVISION (if no CRITICAL flags)

When scanning episode prose: exclude fenced code blocks (``` ``` ``` delimited)
from all checks except L3 (ableist terms in code comments are included in L3).

---

### GROUP L — Language and Framing

#### L1 — Protected-Characteristic Stereotyping
**Classification:** CRITICAL
**Source:** `plugin/skills/swc-equity-review/title-vi-reference.md`

Scan all episode bodies for sentences that attribute traits, abilities, or
behaviors to groups defined by race, ethnicity, or national origin. Apply the
three patterns defined in `title-vi-reference.md` (capacity attribution,
stereotype-as-example, differential expectation).

**Pass condition:** No sentences in any episode body match patterns 1–3 from
`title-vi-reference.md`.

**Fail:** For each flagged sentence, produce one flag:

```
[L1] CRITICAL — Protected-characteristic stereotyping:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged sentence or phrase]"
  Pattern matched: [capacity attribution | stereotype-as-example | differential expectation]
  Suggestion: Remove or rewrite to avoid attributing traits to groups defined by
  race, ethnicity, or national origin.
```

---

#### L2 — Gendered Defaults
**Classification:** Non-critical
**Sources:** `plugin/skills/swc-equity-review/swc-pedagogy.md` and
`plugin/skills/swc-equity-review/uw-inclusive-language.md` (L2 extension table)

Scan episode prose for gendered language patterns listed in `swc-pedagogy.md`
Check L2 (singular generic "he/him/his", gendered job titles, asymmetric marking,
"guys" as group address, "man-hours"/"man-made") plus the additional terms in the
L2 extension table in `uw-inclusive-language.md` (freshman, upperclassman,
housekeeping, manning, manpower, ladies/gals, mankind, virgin, webmaster).

**Pass condition:** No episode prose uses any gendered term from either source.

**Fail:** For each instance found, produce one flag:

```
[L2] Gendered default:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged word or phrase in context]"
  Pattern: [singular generic pronoun | gendered job title | asymmetric marking | group address | man-hours/man-made]
  Suggestion: [specific replacement from swc-pedagogy.md L2 table]
```

---

#### L3 — Ableist Language
**Classification:** Non-critical
**Sources:** `plugin/skills/swc-equity-review/swc-pedagogy.md` and
`plugin/skills/swc-equity-review/uw-inclusive-language.md` (L3 extension table)

Scan episode prose and code comments for terms listed in `swc-pedagogy.md`
Check L3 plus the additional terms in the L3 extension table in
`uw-inclusive-language.md` (blind to/blind spot, deaf to, cripple/crippling,
dumb/dumb-down, normal implying disability is abnormal, see in instructions,
gray beard). Code blocks are included for this check; only scan comments within
code blocks (lines starting with `#`, `//`, `--`, or `<!--`).

**Pass condition:** None of the listed terms from either source appear in episode
prose or code comments.

**Fail:** For each instance found, produce one flag:

```
[L3] Ableist language:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged term in context]"
  Suggestion: Remove the term or replace with a literal description of the
  intended meaning (e.g., "sanity check" → "validation check").
```

---

#### L4 — Racially-coded and Culturally Appropriative Technical Language
**Classification:** Non-critical
**Source:** `plugin/skills/swc-equity-review/uw-inclusive-language.md`

Scan episode prose for technical terms with documented racial or cultural harm,
as listed in `uw-inclusive-language.md` Check L4. This covers version-control
terminology (master branch, master/slave), security terminology (blacklist/whitelist,
blackbox), process terms (tribal knowledge, brown bag, mob programming), and
culturally appropriative role or metaphor terms (ninja, guru, sherpa, pow wow,
spirit animal, totem pole, off the reservation, peanut gallery).

Terms that appear only within quoted command or tool output blocks are not flagged,
but flag any episode that uses such a term in prose without acknowledging the legacy
and showing the inclusive alternative.

**Pass condition:** No episode prose uses any term listed in the L4 table in
`uw-inclusive-language.md`.

**Fail:** For each instance found, produce one flag:

```
[L4] Racially-coded or culturally appropriative term:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged term in context]"
  Category: [version control | security | process | cultural appropriation | miscellaneous]
  Preferred alternative: [term from uw-inclusive-language.md L4 table]
  Suggestion: Replace the term in prose. If the term appears in tool output the
  learner will see, add a brief note acknowledging the legacy term and showing
  the inclusive alternative.
```

---

### GROUP R — Representation in Examples

#### R1 — Persona Diversity
**Classification:** Non-critical

Collect all named characters, personas, or illustrative people across all episode
bodies. If `workshop-personas.md` is present, include all names listed there.
Assess whether the full set of names reflects demographic diversity, using name
cultural origin as a proxy.

**Pass condition (all three must hold):**
1. At least 3 distinct names are present across the full workshop
2. Not all names share a single cultural or linguistic origin (e.g., all Western
   European, all East Asian)
3. No single group defined by apparent name origin comprises more than 70% of
   all named personas

**Fail conditions:**

If fewer than 3 total names are found across all episodes and `workshop-personas.md`:

```
[R1] Persona diversity — insufficient sample:
  Total named personas found: [N]
  A diversity assessment requires at least 3 distinct names.
  Suggestion: Add named characters to worked examples, or expand
  workshop-personas.md to include at least 3 personas with varied backgrounds.
```

If 3 or more names are found but diversity conditions 2 or 3 fail:

```
[R1] Persona diversity — limited range:
  Named personas found: [comma-separated list of names]
  Apparent origin distribution: [summary, e.g. "4 of 5 names are Western European"]
  Suggestion: Add named characters from varied cultural and linguistic backgrounds
  to better reflect the global research community.
```

---

#### R2 — Scenario Cultural Assumptions
**Classification:** Non-critical
**Source:** `plugin/skills/swc-equity-review/title-vi-reference.md`

Scan episode prose and data examples for patterns listed in `title-vi-reference.md`
Check R2 (US/UK government IDs, financial identifiers, phone/date formats assumed
without caveat).

**Pass condition:** Any scenario using national-context data either (a) uses
generic/international forms, or (b) explicitly names the national context so
learners understand it is illustrative.

**Fail:** For each instance found, produce one flag:

```
[R2] National-context assumption:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged example or phrase]"
  Pattern: [US government ID | UK-specific | US financial | phone format | date format | other]
  Suggestion: [specific alternative from title-vi-reference.md R2 table, or "Add an
  explicit note that this example uses [country] conventions."]
```

---

### GROUP I — International Accessibility

#### I1 — Idiomatic Expressions
**Classification:** Non-critical
**Source:** `plugin/skills/swc-equity-review/swc-pedagogy.md`

Scan episode prose for idiomatic expressions listed in `swc-pedagogy.md` Check I1.

**Pass condition:** No flagged idiomatic expressions appear in prose.

**Fail:** For each instance found, produce one flag:

```
[I1] Idiomatic expression:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged idiom in context]"
  Suggestion: Replace with literal language that conveys the same meaning
  (e.g., "ballpark figure" → "rough estimate").
```

---

#### I2 — Culturally Specific References
**Classification:** Non-critical
**Source:** `plugin/skills/swc-equity-review/swc-pedagogy.md`

Scan episode prose for culturally specific references listed in `swc-pedagogy.md`
Check I2 (US/UK sports, US cultural events, region-specific TV/food/political
references used without context).

**Pass condition:** Any cultural reference is either internationally recognized or
explicitly framed as a regional example.

**Fail:** For each instance found, produce one flag:

```
[I2] Culturally specific reference:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged reference in context]"
  Category: [US sports | UK sports | US cultural event | entertainment | food | political figure]
  Suggestion: Replace with an internationally recognized example, or add an
  explicit note that this is a [region] cultural reference used for illustration.
```

---

### GROUP T — Tone and Welcome

#### T1 — Gatekeeping Language
**Classification:** Non-critical
**Source:** `plugin/skills/swc-equity-review/swc-pedagogy.md`

Scan episode prose for words and phrases listed in `swc-pedagogy.md` Check T1
that imply the content should be obvious, that struggling is abnormal, or that
some learners do not belong.

Note: flag "just" only when used as a minimizer of complexity (e.g., "just run the
command", "just add a line"). Do not flag "just" used as a time word or adverb of
recentness.

**Pass condition:** None of the listed minimizing terms appear in episode prose.

**Fail:** For each instance found, produce one flag:

```
[T1] Gatekeeping language:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged word or phrase in context]"
  Suggestion: Remove the minimizing word, or reframe to acknowledge that learning
  this takes effort (e.g., "simply run" → "run"; "obviously" → remove).
```

---

#### T2 — Deficit Framing
**Classification:** Non-critical
**Source:** `plugin/skills/swc-equity-review/swc-pedagogy.md`

Scan episode prose for deficit-framing patterns listed in `swc-pedagogy.md`
Check T2 (even-beginners framing, assumed prior failure, condescending reassurance,
implied low bar, struggle-as-default framing).

**Pass condition:** No episode prose uses deficit-framing patterns listed in
`swc-pedagogy.md` T2.

**Fail:** For each instance found, produce one flag:

```
[T2] Deficit framing:
  Episode: [label] ("[title]")
  Quoted text: "[the flagged phrase in context]"
  Pattern: [even-beginners | assumed prior failure | condescending reassurance | implied low bar | struggle-as-default]
  Suggestion: [specific alternative from swc-pedagogy.md T2 table]
```

---

## Section 4 — Confirmation, Verdict, and Output File

### Confirmation Prompt

After running all checks and before writing any file, print:

```
Equity review complete. Ready to write:
  Output: equity-review.md
  Episodes reviewed: [N]
  Flags found: [total count] ([critical count] critical, [non-critical count] non-critical)

Proceed? (yes/no)
```

If the user replies **no**, print `Equity review cancelled. No files written.`
and halt. Do not write any files.

### Verdict Rules

Apply in order. The first matching rule determines the verdict.

```
REQUIRES SUBSTANTIAL REWORK
  — if any CRITICAL flag is present (from L1)

NEEDS REVISION
  — if no CRITICAL flags are present, but one or more non-critical flags
    are present (from L2, L3, L4, R1, R2, I1, I2, T1, or T2)

READY
  — if no flags of any kind were produced
```

### Output File

**Path:** `equity-review.md` in the project root.

**Write the report** using this template (overwrite if a prior report exists):

```markdown
# Equity Review

**Workshop:** [workshop title from outline/plan.md, or "Unknown" if not parseable]
**Reviewed:** [YYYY-MM-DD]
**Episodes reviewed:** [N]
**Verdict:** [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

[If workshop-personas.md was not found, add:]
**Note:** workshop-personas.md was not found. The persona-scoped portion of
check R1 was not applied; only named characters in episode bodies were assessed.

---

## Flagged Issues

[If no flags were produced, write exactly:]
None — all checks passed.

[For each flag, in check-code order (L1 → L2 → L3 → L4 → R1 → R2 → I1 → I2 → T1 → T2), write:]

### [Flag code] — [brief label, e.g. "Gendered default: 'chairman'"]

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
[READY:] All checks passed. This workshop is ready for digital accessibility review.
[NEEDS REVISION:] [N] non-critical issue(s) flagged. Address before proceeding
to digital accessibility review.
[REQUIRES SUBSTANTIAL REWORK:] [N] critical issue(s) flagged. Resolve these
before proceeding.

---

*Generated by /swc-equity-review — Stage 6 of the SWC workshop development pipeline.*
*Re-run after revisions to update this report.*
```

### Conversation Summary

After writing the report, print to the conversation:

```
Equity review complete: [READY | NEEDS REVISION | REQUIRES SUBSTANTIAL REWORK]

  Episodes reviewed: [N]
  Report:            equity-review.md

  Critical flags:     [N]
  Non-critical flags: [N]
  Checks passed:      [N of applicable checks]
```

If the verdict is READY, append:

```
This workshop is ready for digital accessibility review. Run /swc-digital-accessibility-review to continue.
```

If the verdict is NEEDS REVISION or REQUIRES SUBSTANTIAL REWORK, append:

```
See equity-review.md for details.
Re-run /swc-equity-review after making revisions.
```

---

## Section 5 — Constraints and Edge Cases

- **`outline/episodes/` missing or empty:** Halt with Guard 1 message. Do not
  write any files.

- **One or more episodes contain the placeholder line:** Halt with Guard 2 message,
  listing every offending file. Do not write any files.

- **Any reference file missing** (`title-vi-reference.md`, `swc-pedagogy.md`, or
  `uw-inclusive-language.md`): Halt with Guard 3 message, naming the missing file.
  Do not write any files.

- **`workshop-personas.md` not found:** Note it in the report header. Skip
  persona-scoped portion of R1 (use only names from episode bodies). Do not halt.

- **Fewer than 3 total named personas across episodes and personas file:** R1 produces
  the "insufficient sample" flag variant rather than the "limited range" variant.
  Not an error; do not halt.

- **Episodes have no prose body (frontmatter only):** All body-scanning checks
  produce no flags for those episodes. Not an error; do not halt.

- **Episode file has no `label` field in frontmatter:** Reference the episode by
  its filename in all flag text. Do not halt.

- **`outline/plan.md` not found:** The workshop title in the report header is written
  as "Unknown". Do not halt. (plan.md is not required for equity checks.)

- **User answers "no" to confirmation prompt:** Print `Equity review cancelled.
  No files written.` and halt. Do not write any files.

- **`equity-review.md` already exists (rerun):** Overwrite it completely. Do not
  append. The report always reflects the current state of the workshop at the time
  of the most recent invocation.
