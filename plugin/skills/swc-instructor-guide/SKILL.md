# Skill: swc-instructor-guide

**Trigger:** This skill runs when the user invokes `/swc-instructor-guide`.

**Purpose:** Generates a complete instructor facilitation guide for the workshop — timing
guidance, per-episode facilitation notes, day-level pacing strategies, anticipated questions
about cut topics, and domain adaptation notes. Written for a human facilitator who may not
be the same person who designed the curriculum. This is Stage 8 of the workshop development
pipeline; it runs after review passes (Stages 4–6) and before final rendering (Stage 9).

**Guard check:** On invocation, verify that `episodes/` exists and contains at least one
`.md` file. If not, halt immediately and print:

```
No episode files found in episodes/.
Please run /swc-repo-scaffold first to generate the lesson repo with scaffolded episode files,
then complete episode content before invoking this skill.
```

Also verify that `outline/plan.md` exists. If not, halt immediately and print:

```
outline/plan.md not found. The instructor guide requires workshop plan metadata.
Please ensure the workshop outline is complete before invoking this skill.
```

Do not proceed and do not write any files if either guard check fails.

---

## Section 2 — Parameter Collection and Confirmation

Read `outline/plan.md` to extract default values before prompting. Specifically, read:

- The workshop title (from the plan heading or Event Parameters section)
- Event duration in days and hours/day (from Event Parameters)
- Audience level (from Event Parameters)

Then collect the following from the user:

**Optional (press Enter to accept default):**
- `workshop_title` — Human-readable workshop title. Default: title extracted from `outline/plan.md`.
- `output_filename` — Output filename. Default: `instructor-guide.md`.

Check whether `workshop-personas.md` exists and whether `outline/cut-topics.md` exists.
Note both for the confirmation summary and for conditional section generation.

Check whether `instructor-guide.md` (or the custom output filename) already exists in the
project root. If so, include a warning in the confirmation prompt.

After collecting parameters, count all `.md` files in `episodes/` and display the following
confirmation summary, then wait for the user to type `yes` or `no` before writing anything:

```
Ready to generate instructor guide. Please confirm:

  Input:     episodes/ ([N] episode files)
             outline/plan.md
             workshop-personas.md: [found / not found — Domain Adaptation section will be omitted]
             outline/cut-topics.md: [found / not found — Anticipated Questions section will be omitted]
  Output:    [output_filename]
  Title:     [workshop_title]
  Duration:  [N] day(s) × [H] hours/day
  Audience:  [audience level]
  Workshop type: [traditional / genAI]
  [⚠ [output_filename] already exists and will be overwritten. — include only if file exists]

Proceed? (yes / no)
```

If the user answers `no`, stop. Do not write any files.

---

## Section 3 — Workflow Steps

Execute these steps in order after the user confirms.

### Step 1: Read Source Files

- Read all `.md` files in `episodes/` in ascending `NN-` prefix order
- Read `outline/plan.md` in full
- If `outline/workshop-config.yaml` exists: read it; extract `event.workshop_type`;
  store as `workshop_type`. Default to `traditional` if the file is not found, the
  field is absent, or the value is not `genAI`. Do NOT halt if the file is missing.
- If `workshop-personas.md` exists: read it in full; set `has_personas = true`
- If `workshop-personas.md` does not exist: set `has_personas = false`; print:
  `workshop-personas.md not found — skipping Domain Adaptation section`
- If `outline/cut-topics.md` exists: read it in full; set `has_cut_topics = true`
- If `outline/cut-topics.md` does not exist: set `has_cut_topics = false`; print:
  `outline/cut-topics.md not found — skipping Anticipated Questions section`

### Step 2: Parse Episode Data

From the frontmatter of every episode file, extract:
- `title` — episode display title
- `label` — unique slug
- `options.teaching` — teaching minutes (integer)
- `options.exercises` — exercise minutes (integer)
- `options.day` — day number (integer)
- `options.slot` — `morning` or `afternoon`
- `options.objectives` — list of learning objectives
- `options.prerequisites` — list of prerequisite labels (may be absent)

Build two data structures:

**Episode registry** (lookup by label):
```
label → { title, filename, day, slot, teaching, exercises, objectives, prerequisites }
```

**Day map** (episodes grouped by day):
```
day_number → [ ordered list of episode entries for that day ]
```

If any episode file has unparseable YAML frontmatter, log the filename and skip that
episode with a note in the guide. Continue processing other episodes. Do not halt.

If an episode frontmatter is missing `options.objectives`, record the field as absent
for use in Step 6.

### Step 3: Parse Plan Data

From `outline/plan.md`, extract:

- **Event Parameters (Section 1):** workshop title, days, hours/day, audience level
- **Time Budget (Section 3):** usable minutes per day, buffer per day (if present)
- **Day-by-Day Schedule (Section 4):** ordered episode sequence and day assignments

For each day, calculate the buffer:
```
buffer_minutes = usable_minutes_per_day - sum(teaching + exercises for all episodes on that day)
```

If `usable_minutes_per_day` is not parseable from the plan, use
`hours_per_day × 60 - 30` as a conservative estimate (30 min reserved for breaks).

Classify each day:
- `buffer >= 15`: "buffer-available day" — can use time for extended exercises or Q&A
- `0 <= buffer < 15`: "tight day" — on-track but no slack
- `buffer < 0`: "over-scheduled day" — must abbreviate or cut

### Step 4: Parse Optional Files

**If `has_personas = true`:**
From `workshop-personas.md`, extract:
- Persona names and research domains
- Career stages or experience levels
- Any domain-specific concerns or background knowledge listed

**If `has_cut_topics = true`:**
From `outline/cut-topics.md`, extract the cut topics table:
- Topic name/title
- Reason for cutting (if present)
- Any "redirect to Part 2" notes (if present)

### Step 5: Generate Workshop Overview Section

Compose the opening section of the instructor guide:

- Restate the workshop title, duration (N days × H hours), and audience level
- Summarize the workshop purpose drawn from `outline/plan.md` Section 1 or any
  overview text present in the plan
- List the total episode count and indicate whether a capstone is present
- Note whether this is part of a series (if the plan references a Part 2 or series context)
- Include a brief statement of pedagogical intent: what learners are expected to be able
  to do by the end of the workshop (draw from final-day episode objectives)

### Step 6: Generate Per-Episode Facilitation Notes

For each episode in `episodes/` (in `NN-` prefix order):

1. Write an episode-level subsection headed `### [NN]. [Episode Title]`
2. Include episode metadata line: `**Day [N] | [slot] | [teaching] min teaching + [exercises] min exercises**`
3. List objectives from frontmatter (bullet list). If objectives are absent, write:
   `<!-- No objectives found in episode frontmatter — add objectives to episode file -->`
4. If the episode has prerequisites: list them by title (resolved from episode registry).
   If a prerequisite label is not in the registry, insert it as-is with:
   `<!-- Prerequisite not resolved: [label] -->`
5. Write the facilitation placeholder blocks.

**If `workshop_type: traditional` or absent** — write the standard four blocks:

```markdown
**Timing Guidance**
<!-- Instructor to fill: note where this episode typically runs long or short, and which
     sections learners want to linger on versus move through quickly -->

**Common Sticking Points**
<!-- Instructor to fill: anticipated misconceptions, concepts that confuse learners,
     and how to recognize when the room is lost on this topic -->

**Suggested Demonstrations**
<!-- Instructor to fill: live demo ideas that work well for this episode; note any
     setup requirements or environment dependencies -->

**Discussion Prompts**
<!-- Instructor to fill: questions to ask the room during teaching; include both
     formative check questions and open-ended discussion starters -->
```

**If `workshop_type: genAI`** — write five blocks; replace "Suggested Demonstrations"
with the Instructor Prompt Playbook and append two additional blocks:

```markdown
**Timing Guidance**
<!-- Instructor to fill: note where this episode typically runs long or short, and which
     sections learners want to linger on versus move through quickly -->

**Common Sticking Points**
<!-- Instructor to fill: anticipated misconceptions, concepts that confuse learners,
     and how to recognize when the room is lost on this topic -->

**Instructor Prompt Playbook**
<!-- Instructor to fill:
     PROMPT: The prompt you will type during the anchor demo (after learners report back
       in the Explore–Compare–Debrief pattern). Write it out verbatim so you can paste or
       type it consistently across deliveries.
     EXAMPLE RESPONSE: What a high-quality AI response to this prompt looks like.
       Note what makes it good — structure, specificity, edge-case handling, etc.
     DEBRIEF TALKING POINTS:
       - What makes this prompt effective (specificity, context provided, constraints stated)
       - Which learner variations from the report-back are valid alternative approaches
       - What failure modes to demonstrate deliberately (e.g. an under-specified prompt
         that produces plausible but incorrect output)
     WORKFLOW CONTRAST NARRATION:
       How you would have done this task before LLMs (e.g. "I'd have searched Stack Overflow
       for X, then adapted the top answer"). What is different about the thinking required now.
       The honest trade-off: what LLMs give you faster, what still requires verification,
       and why. See genai-teaching-reference.md Section 7. -->

**Discussion Prompts**
<!-- Instructor to fill: questions to ask the room during teaching; include both
     formative check questions and open-ended discussion starters -->

**Handling Divergent Outputs**
<!-- Instructor to fill: how to manage the room when learners have different AI outputs
     after an exercise; suggested check-in questions that assess criteria not content
     (e.g. "Does your output do X?" rather than "Does your output look like mine?");
     how to use the report-back phase of Explore–Compare–Debrief productively -->

**Verification Checkpoints**
<!-- Instructor to fill: specific tests, commands, or checks learners can run to
     verify their AI-generated output is correct; note any common failure modes
     where AI output appears correct but fails on edge cases -->
```

### Step 7: Generate Day-Level Pacing Guidance

For each day (in ascending order), write a subsection headed `### Day [N]`:

1. List all episodes scheduled for that day with their timing:
   `- [Episode Title]: [teaching + exercises] min total`
2. Calculate and display the buffer:
   `Total scheduled: [X] min | Available: [Y] min | Buffer: [Z] min`
3. Write pacing notes based on day classification:

**If buffer >= 15 (buffer-available day):**
```markdown
**Buffer Available ([Z] min)**
<!-- Instructor to fill: how to use buffer time productively — extended exercises,
     additional Q&A, deeper dives into a specific topic, or scheduled breaks -->
```

**If 0 <= buffer < 15 (tight day):**
```markdown
**Tight Day ([Z] min buffer)**
<!-- Instructor to fill: this day has minimal slack; note which episodes can be
     abbreviated if running behind, and what to defer to Q&A time or post-workshop -->
```

**If buffer < 0 (over-scheduled day):**
```markdown
**Over-Scheduled Day ([|Z|] min over budget)**
⚠ This day is over-scheduled. Consider abbreviating or deferring content.
<!-- Instructor to fill: which episodes or sections to abbreviate; what to move
     to optional follow-up; how to keep learners engaged while moving quickly -->
```

### Step 8: Generate Anticipated Questions About Cut Topics (conditional)

**If `has_cut_topics = false`:** Skip this step entirely. Do not write this section.

**If `has_cut_topics = true`:**

Write a section headed `## Anticipated Questions About Cut Topics`.

Include an introductory sentence explaining that these topics were considered but cut
during planning, and instructors may receive questions about them.

For each row in the cut topics table, write:

```markdown
**Q: What about [topic name]?**
<!-- Instructor to fill: suggested response and redirect; note if this topic is
     covered in Part 2 or elsewhere in the series -->
```

### Step 9: Generate Domain Adaptation Notes (conditional)

**If `has_personas = false`:** Skip this step entirely. Do not write this section.

**If `has_personas = true`:**

Write a section headed `## Domain Adaptation Notes`.

Include an introductory sentence noting that the workshop serves learners from multiple
research domains and that instructors can adapt examples and datasets to increase relevance.

For each persona domain extracted in Step 4, write:

```markdown
**For [domain] audiences:**
<!-- Instructor to fill: domain-specific datasets, examples, or analogies that
     resonate with [domain] researchers; note any domain-specific terminology differences -->
```

### Step 10: Write Output File

Assemble all sections in order (see Section 4 for the complete template structure) and
write to `[output_filename]` in the project root.

If the file already exists: overwrite it entirely. Do not merge or append.

After writing, print:

```
Instructor guide written to [output_filename].

  Sections included:
    ✓ Workshop Overview and Pedagogical Intent
    ✓ Per-Episode Facilitation Notes ([N] episodes)
    ✓ Day-Level Pacing Guidance ([N] days)
    [✓ Anticipated Questions About Cut Topics — if has_cut_topics]
    [✓ Domain Adaptation Notes — if has_personas]
    ✓ Setup and Logistics Checklist

Next step: open instructor-guide.md and fill in the <!-- Instructor to fill: ... -->
placeholders with your facilitation experience and domain knowledge.
Run /swc-jupyter-book when the lesson site is ready to render.
```

If any prerequisite labels were unresolvable (Step 6), append a warning:

```
⚠ Unresolved prerequisite labels (check episodes/ for typos):
  - [label] in episode [filename]
```

---

## Section 4 — Output File Specifications

### `instructor-guide.md` Template

```markdown
# Instructor Guide: [workshop_title]

**Generated:** [YYYY-MM-DD]
**Duration:** [N] day(s) × [H] hours/day
**Audience:** [audience level]
**Episodes:** [N] total

---

## 1. Workshop Overview and Pedagogical Intent

[Workshop purpose drawn from outline/plan.md. Describe what learners will be able to
do by the end of the workshop, and the pedagogical approach. Include series context
if applicable.]

**By the end of this workshop, learners will be able to:**
[List final-day episode objectives as a combined bullet list — these represent the
cumulative workshop outcomes]

---

## 2. Per-Episode Facilitation Notes

[One subsection per episode, generated from Step 6.]

### [NN]. [Episode Title]

**Day [N] | [slot] | [teaching] min teaching + [exercises] min exercises**

**Learning Objectives:**
- [objective 1]
- [objective 2]

[Prerequisites block — omit entirely if no prerequisites:]
**Prerequisites:** [Episode Title A](NN-label-a.md), [Episode Title B](NN-label-b.md)

**Timing Guidance**
<!-- Instructor to fill: note where this episode typically runs long or short, and which
     sections learners want to linger on versus move through quickly -->

**Common Sticking Points**
<!-- Instructor to fill: anticipated misconceptions, concepts that confuse learners,
     and how to recognize when the room is lost on this topic -->

[If workshop_type: traditional — include this block:]
**Suggested Demonstrations**
<!-- Instructor to fill: live demo ideas that work well for this episode; note any
     setup requirements or environment dependencies -->

[If workshop_type: genAI — replace Suggested Demonstrations with these three blocks:]
**Instructor Prompt Playbook**
<!-- Instructor to fill:
     PROMPT: The prompt you will type during the anchor demo (after learners report back).
       Write it out verbatim so you can paste or type it consistently across deliveries.
     EXAMPLE RESPONSE: What a high-quality AI response to this prompt looks like.
       Note what makes it good — structure, specificity, edge-case handling, etc.
     DEBRIEF TALKING POINTS:
       - What makes this prompt effective
       - Which learner variations are valid alternative approaches
       - What failure modes to demonstrate deliberately
     WORKFLOW CONTRAST NARRATION:
       How you would have done this before LLMs. The honest trade-off. -->

**Handling Divergent Outputs**
<!-- Instructor to fill: how to manage the room when learners have different AI outputs;
     check-in questions that assess criteria not content -->

**Verification Checkpoints**
<!-- Instructor to fill: tests or checks learners can run; common failure modes where
     AI output appears correct but fails on edge cases -->

**Discussion Prompts**
<!-- Instructor to fill: questions to ask the room during teaching; include both
     formative check questions and open-ended discussion starters -->

---

## 3. Day-Level Pacing Guidance

[One subsection per day, generated from Step 7.]

### Day [N]

- [Episode Title]: [X] min total
- [Episode Title]: [X] min total

Total scheduled: [X] min | Available: [Y] min | Buffer: [Z] min

[Buffer pacing block — one of three variants based on buffer classification from Step 7]

---

## 4. Anticipated Questions About Cut Topics

[Include only if has_cut_topics = true. Omit this section entirely if absent.]

The following topics were considered for this workshop but cut during planning.
Learners may ask about them; suggested responses are below.

**Q: What about [topic name]?**
<!-- Instructor to fill: suggested response and redirect; note if this topic is
     covered in Part 2 or elsewhere in the series -->

---

## 5. Domain Adaptation Notes

[Include only if has_personas = true. Omit this section entirely if absent.]

This workshop serves learners from multiple research domains. The examples and datasets
used in teaching can be adapted to increase relevance for different audiences.

**For [domain] audiences:**
<!-- Instructor to fill: domain-specific datasets, examples, or analogies that
     resonate with [domain] researchers; note any domain-specific terminology differences -->

---

## 6. Setup and Logistics Checklist

Use this checklist before each workshop delivery.

[If workshop_type: genAI — include this block first:]
**AI Tool Access (genAI workshop)**
<!-- Instructor to fill: which AI tool(s) this workshop uses (Claude, ChatGPT, GitHub
     Copilot, etc.); account creation or API key setup instructions; rate limit
     awareness (free tiers may throttle during workshop); fallback plan if a service
     is unavailable or slow -->

**Environment and Tools**
<!-- Instructor to fill: software installation requirements, account setup, data downloads -->

**Before Day 1**
<!-- Instructor to fill: pre-workshop communications, setup testing, helper coordination -->

**Each Morning**
<!-- Instructor to fill: room setup, connection testing, learner check-in routine -->

**Wrap-Up**
<!-- Instructor to fill: post-workshop survey, follow-up resources to share, feedback collection -->
```

---

## Section 5 — Constraints and Edge Cases

- **No `episodes/` directory or no `.md` files found:** Halt immediately with the guard-check
  message from Section 1. Do not write any files.

- **`outline/plan.md` absent or unparseable:** Halt immediately with the guard-check message
  from Section 1. Do not write any files.

- **`workshop-personas.md` not found:** Print `workshop-personas.md not found — skipping Domain
  Adaptation section` during Step 1 execution. Omit Section 5 (Domain Adaptation Notes) from
  the output file entirely. Do not write an empty section heading. Continue processing.

- **`outline/cut-topics.md` not found:** Print `outline/cut-topics.md not found — skipping
  Anticipated Questions section` during Step 1 execution. Omit Section 4 (Anticipated Questions
  About Cut Topics) from the output file entirely. Do not write an empty section heading.
  Continue processing.

- **Episode frontmatter YAML is unparseable:** Log the episode filename and skip that episode.
  Print: `⚠ Could not parse frontmatter in [filename] — episode skipped`. Continue processing
  remaining episodes. Do not halt.

- **Episode has no `options.objectives` in frontmatter:** Write the Objectives subsection with:
  `<!-- No objectives found in episode frontmatter — add objectives to episode file -->`
  Do not halt. Continue processing.

- **Episode prerequisite label not in registry:** Insert the label as-is with:
  `<!-- Prerequisite not resolved: [label] -->`
  Collect all unresolved labels and list them in the post-write confirmation (Step 10).

- **Day has negative buffer (over-scheduled):** Write the over-scheduled pacing block with the
  absolute value of the buffer. Do not halt. Flag in the pacing section with the `⚠` prefix
  as shown in Step 7.

- **`usable_minutes_per_day` not parseable from plan:** Use `hours_per_day × 60 - 30` as a
  conservative estimate. Note in the pacing section:
  `<!-- Buffer calculated from hours/day × 60 − 30; verify against outline/plan.md -->`

- **Rerun (`instructor-guide.md` already exists):** The user confirmed overwrite in the Section 2
  confirmation prompt. Overwrite the file entirely. Do not merge or append. If the file exists
  at confirmation time, include the overwrite warning in the prompt as specified in Section 2.

- **User provides a custom `output_filename`:** Use that filename throughout. All references to
  `instructor-guide.md` in messages and the post-write confirmation use the custom filename.

- **`outline/plan.md` has no parseable buffer/time budget information:** Fall back to displaying
  scheduled totals per day without a buffer calculation. Omit the buffer line and classification
  block. Note in each day section:
  `<!-- Buffer not calculated — time budget not found in outline/plan.md -->`
