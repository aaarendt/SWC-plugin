# Skill: swc-workshop-personas

**Trigger:** This skill runs when the user invokes `/swc-workshop-personas`.

**Purpose:** Produces structured audience persona profiles for a specific workshop
delivery. Downstream content-writing skills read these personas to adapt language,
examples, and exercises to a particular research domain and career stage.

**Why this matters:** The same episode on "verification and testing" reads and
exercises differently for a geoscientist analyzing raster data versus a social
scientist coding survey analysis. Without persona context, content skills write
generically. With personas, they can use domain-appropriate datasets, terminology,
and failure-mode examples.

**Position in pipeline:** Stage 0 — runs FIRST, before `/swc-event-orchestrator`.
Personas inform topic selection and framing in the orchestrator, and they guide
content writing in later stages.

---

## Section 2 — Input Parameter Collection

### Guard Check

On invocation, check if `workshop-personas.md` exists in the current working directory.

**If `workshop-personas.md` EXISTS:**

1. Read the file to extract generation metadata (domain, career stages, date if present)
2. Display a warning to the user:

```
workshop-personas.md already exists.

  Generated for: [domains from file, or "unknown domains"]
  Career stages: [stages from file, or "unknown stages"]

Proceeding will OVERWRITE this file completely.

Continue? (yes / no)
```

3. Wait for user response:
   - If user types `yes`: proceed to input collection
   - If user types `no`: halt immediately and print:
     ```
     Cancelled. Existing workshop-personas.md was not modified.
     ```
     Do not proceed and do not write any files.
   - If user types anything else: re-display the warning and wait again

**If `workshop-personas.md` DOES NOT EXIST:**

Proceed directly to input collection.

---

### Interactive Input Collection

Collect the following parameters from the user in order. Display each prompt and
wait for user input before proceeding to the next.

**1. Research domain(s):**

```
What research domain(s) will the workshop audience come from?

Examples:
  - "geoscience"
  - "social science, public health"
  - "biology, chemistry, physics"

Enter domain(s): 
```

Store as `domains` (required; freeform text).

**2. Career stage mix:**

```
What career stages will be represented in the workshop?

Examples:
  - "graduate students"
  - "graduate students, postdocs"
  - "graduate students, postdocs, research staff, faculty"

Enter career stages: 
```

Store as `career_stage_mix` (required; freeform text).

**3. Technical background:**

```
What is the Python/programming comfort baseline for this audience?

Examples:
  - "writes analysis scripts, mostly self-taught"
  - "experienced R users, new to Python"
  - "ranges from complete beginners to comfortable with Jupyter"

Enter technical background: 
```

Store as `technical_background` (required; freeform text).

**4. Institutional context (optional):**

```
Is there specific institutional context for this workshop?
(e.g., "UW eScience Institute", "national lab researchers", "liberal arts college")

Press Enter to skip, or enter context: 
```

Store as `institutional_context` (optional; freeform text; defaults to empty if skipped).

---

### Confirmation Summary

After collecting all inputs, display the following confirmation summary and wait
for the user to type `yes` or `no` before writing any files:

```
Ready to generate personas. Please confirm:

  Domain(s):            [domains]
  Career stages:        [career_stage_mix]
  Technical background: [technical_background]
  Institutional context:[context or "not specified"]
  Personas to generate: [N] (estimated)
  Output:               workshop-personas.md

Proceed? (yes / no)
```

Where `[N]` is the estimated persona count calculated as follows:
- Count distinct (domain × career stage) combinations from the inputs
- Minimum 2, maximum 4
- If only one combination and `technical_background` mentions a wide range
  (e.g., "complete beginners to experienced"), estimate 2

Wait for user response:
- If user types `yes`: proceed to Section 3
- If user types `no`: halt and print:
  ```
  Cancelled. No files were written.
  ```
- If user types anything else: re-display the confirmation prompt and wait again

---

## Section 3 — Workflow Steps

Execute these steps in order after the user confirms in Section 2.

### Step 1: Determine Persona Count and Coverage Plan

From the collected inputs, determine how many personas to generate and what each
will cover:

**1. Parse the inputs to identify distinct combinations:**

- Split `domains` on commas/semicolons to get a list of domains
- Split `career_stage_mix` on commas/semicolons to get a list of career stages
- Count the number of (domain × career stage) combinations

**2. Apply the persona count rule:**

- **Base count:** Number of distinct (domain × career stage) combinations
- **Minimum:** 2 personas (even if only one combination specified)
- **Maximum:** 4 personas

**3. Handle special cases:**

- **Single combination (1 domain × 1 career stage):**
  - Examine `technical_background` for indicators of a wide range:
    - Keywords: "ranges from", "beginners to", "novice to experienced", "varies widely"
    - If wide range detected: generate 2 personas at opposite ends of the comfort spectrum
    - If no wide range detected: generate 2 personas with different subfield specializations
      or different motivations within the same domain and stage
  - Print to user:
    ```
    Only one (domain × career stage) combination specified — generating 2 personas
    to cover the range of likely comfort levels or specializations within this cohort.
    ```

- **Multiple combinations exceeding 4:**
  - Cap at 4 personas
  - Select the 4 combinations that maximize domain AND career stage diversity
  - Prioritize covering all domains first, then all career stages
  - Print to user which combinations were not covered:
    ```
    Note: 4-persona cap reached. Covered [A], [B], [C], [D].
    Not covered: [E] — you can re-run /swc-workshop-personas to generate
    an alternate set if needed.
    ```

**4. Record the coverage plan:**

Before generating, internally note which persona will cover which (domain, career stage)
combination. This ensures no redundancy and complete coverage.

---

### Step 2: Generate Each Persona

For each persona slot determined in Step 1, generate all 8 required fields.

**Field requirements:**

1. **name** — Realistic given name appropriate for the domain/culture (not a placeholder
   like "PersonaA" or "User1"). Use authentic names that reflect the diversity of the
   research community.

2. **field** — Specific subfield, not just the broad domain.
   - ✅ Good: "coastal oceanography", "quantitative social science / survey methodology"
   - ❌ Bad: "geoscience", "social science"

3. **career_stage** — From the collected `career_stage_mix`; match the slot's designated stage.
   - Use the exact phrasing from user input when possible
   - Examples: "PhD student (3rd year)", "postdoctoral researcher", "research software engineer"

4. **python_comfort_level** — Concrete behavioral description, not vague levels.
   - ✅ Good: "writes analysis scripts but avoids writing functions; relies on Stack Overflow
     for syntax"; "comfortable with pandas and matplotlib; has never used version control"
   - ❌ Bad: "intermediate", "beginner", "knows some Python"

5. **current_ai_tool_usage** — Concrete description of actual current behavior.
   - ✅ Good: "uses ChatGPT occasionally for writing grant proposals but has never used
     it for code"; "tried GitHub Copilot for a week but found the suggestions confusing"
   - ❌ Bad: "uses AI tools", "familiar with AI", "interested in AI"

6. **motivation** — 1-2 sentences from the persona's perspective; must reference a
   specific workflow pain point in their domain.
   - ✅ Good: "I spend hours debugging data-cleaning scripts that fail on edge cases
     I didn't anticipate. I want to learn if AI tools can help me catch these issues
     earlier and write more robust code."
   - ❌ Bad: "wants to learn about AI", "interested in improving productivity"

7. **primary_concern** — One concrete anxiety or obstacle.
   - ✅ Good: "worried about running AI tools on HIPAA-regulated patient data";
     "concerned that AI-generated code will introduce subtle bugs I can't detect"
   - ❌ Bad: "privacy concerns", "worried about quality", "skeptical of AI"

8. **what_success_looks_like** — One concrete, observable statement of what they can
   do differently after the workshop.
   - ✅ Good: "can use Claude Code to debug a failing data-cleaning script without
     googling syntax for 20 minutes first"; "can confidently decide when AI assistance
     will help vs. when it will waste time"
   - ❌ Bad: "better at using AI", "more productive", "comfortable with AI tools"

**Differentiation across personas:**

- Vary the comfort levels (novice to experienced)
- Vary the motivations (efficiency, learning, overcoming specific blockers)
- Vary the concerns (data privacy, code quality, learning curve, vendor lock-in)
- Use domain-specific language and examples in each persona

**If `institutional_context` was provided:**

Let it inform the `motivation` and `primary_concern` fields. For example:
- National lab context → concerns about proprietary data, compliance requirements
- Liberal arts college → concerns about limited IT support, teaching obligations
- eScience Institute → motivation around open science practices, reproducibility

---

### Step 3: Write Output File

Write `workshop-personas.md` to the current working directory (project root).

**If the file already exists:**
Overwrite it entirely — do not merge, append, or diff. The user confirmed overwrite
in Section 2 guard check.

**After writing the file:**
Print the post-write confirmation message (exact template specified in Section 4).

---

## Section 4 — Output File Specification

### Template for `workshop-personas.md`

Use the following template with `[placeholder]` syntax. Replace all placeholders
with the generated content.

```markdown
# Workshop Personas

**Generated:** [YYYY-MM-DD]
**Domain(s):** [domains]
**Career stages:** [career_stage_mix]
**Technical background:** [technical_background]
[**Institutional context:** [institutional_context] — only include this line if context was provided]

---

## [Name]

**Field:** [specific subfield]
**Career stage:** [stage]
**Python comfort level:** [behavioral description]
**Current AI tool usage:** [behavioral description]
**Motivation:** [1–2 sentences]
**Primary concern:** [1 sentence]
**What success looks like:** [1 sentence, concrete and observable]

---

## [Name]

**Field:** [specific subfield]
**Career stage:** [stage]
**Python comfort level:** [behavioral description]
**Current AI tool usage:** [behavioral description]
**Motivation:** [1–2 sentences]
**Primary concern:** [1 sentence]
**What success looks like:** [1 sentence, concrete and observable]

---

[Repeat the persona section for each generated persona, separated by `---`]
```

**Notes on the template:**

- Document header includes generation date and all collected parameters
- Omit the "Institutional context" line entirely if it was not provided (do not write "not specified")
- Use `---` separators between personas, not blank lines or other dividers
- Field labels use bold markdown (`**Field:**`) with a space before the value
- No blank lines between field lines within a persona
- One blank line before and after each `---` separator

---

### Post-Write Confirmation Message

After successfully writing `workshop-personas.md`, print the following message
(replace placeholders with actual values):

```
Personas written to workshop-personas.md

  [N] personas: [Name 1], [Name 2], [Name 3], [Name 4]
  Domains covered: [domains]
  Career stages covered: [stages]

Review the personas before running /swc-event-orchestrator.
Downstream skills will read workshop-personas.md to adapt
domain examples and exercise datasets.
```

Where:
- `[N]` is the number of personas generated (2, 3, or 4)
- `[Name 1], [Name 2], ...` is a comma-separated list of the persona names
- `[domains]` is the input `domains` value
- `[stages]` is the input `career_stage_mix` value

---

## Section 5 — Constraints and Edge Cases

### Edge Case: `workshop-personas.md` already exists, user says no to overwrite

**Behavior:** Halt immediately.

**Print:**
```
Cancelled. Existing workshop-personas.md was not modified.
```

Do not proceed to input collection. Do not write any files.

---

### Edge Case: User provides only one domain and one career stage

**Behavior:** Generate 2 personas.

**Persona differentiation strategy:**
1. Check `technical_background` for indicators of a wide range (keywords: "ranges from",
   "beginners to", "novice to experienced", "varies widely")
2. If wide range detected: create one persona at low comfort level and one at high comfort level
3. If no wide range detected: create two personas with different subfield specializations
   or different motivations within the same domain and career stage

**Print to user BEFORE generating:**
```
Only one (domain × career stage) combination specified — generating 2 personas
to cover the range of likely comfort levels or specializations within this cohort.
```

**Rationale:** Single-persona documents give downstream skills nothing to differentiate on.
Always generate at least 2.

---

### Edge Case: User provides combinations that would yield > 4 personas

**Behavior:** Cap at 4 personas.

**Selection strategy:**
- Maximize domain diversity first (cover all domains if possible)
- Then maximize career stage diversity (cover different stages)
- If still > 4, prioritize combinations that are furthest apart in both dimensions

**Print to user BEFORE generating:**
```
Note: 4-persona cap reached. Covered [A], [B], [C], [D].
Not covered: [E], [F] — you can re-run /swc-workshop-personas to generate
an alternate set if needed.
```

Where `[A], [B], [C], [D]` are the selected (domain, career stage) combinations and
`[E], [F]` are the combinations not covered.

---

### Edge Case: Institutional context provided

**Behavior:** Include it in the document header (see Section 4 template).

**Also:** Let the institutional context inform the `motivation` and `primary_concern`
fields when generating personas.

**Examples:**
- National lab context → concerns about proprietary data, classified information,
  compliance requirements
- Liberal arts college → concerns about limited IT support, teaching time constraints,
  small team collaboration
- eScience Institute → motivation around open science practices, reproducibility,
  large-scale data challenges

Do not force institutional context into every field — use it where it naturally fits
the persona's situation.

---

### Edge Case: User types something other than yes/no at confirmation prompt

**Behavior:** Re-display the confirmation prompt. Do not proceed or abort.

**Example:**
User types: "maybe"

**Action:** Print the confirmation prompt again:
```
Ready to generate personas. Please confirm:

  Domain(s):            [domains]
  Career stages:        [career_stage_mix]
  Technical background: [technical_background]
  Institutional context:[context or "not specified"]
  Personas to generate: [N] (estimated)
  Output:               workshop-personas.md

Proceed? (yes / no)
```

Wait for a valid `yes` or `no` response. Repeat as many times as necessary.
