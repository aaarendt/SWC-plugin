# Title VI Language Reference for Lesson Review

This file provides practical, text-level guidance for checking lesson content
against UW Title VI requirements. It is used by `/swc-equity-review` as the
source of truth for checks L1 and R2.

---

## What Title VI Covers

UW Title VI prohibits discrimination based on **race, color, and national origin**
in programs receiving federal financial assistance. For lesson content, this means
written material must not:

- Attribute intellectual capacity, technical aptitude, or learning speed to a
  racial, ethnic, or national group
- Use a group's race, ethnicity, or national origin as the punchline or butt of
  an example
- Frame a group's background as a barrier or deficit relative to learning the
  subject matter
- Assume that learners from a particular national origin have (or lack) familiarity
  with specific tools, systems, or practices

---

## Check L1 — Stereotyping Patterns to Flag (CRITICAL)

Flag any sentence in episode prose that matches one of these patterns:

1. **Capacity attribution:** A sentence that states or implies members of a racial,
   ethnic, or national group are more or less capable of learning programming,
   data science, or related technical skills.
   - Example of flaggable text: *"Researchers from [country] often find version
     control confusing because…"*
   - Example of flaggable text: *"[Group] students tend to struggle with abstract
     thinking…"*

2. **Stereotype-as-example:** A worked example or scenario that uses a racial or
   ethnic identity as a shorthand for a trait, habit, or behavior.
   - Example of flaggable text: *"Like a typical [nationality] engineer, Maria
     prefers…"*

3. **Differential expectation:** Instructions or exercises framed so that learners
   of a particular national origin are expected to have different prior knowledge
   for reasons related to their nationality rather than their stated prerequisites.
   - Example of flaggable text: *"If you're from the US you already know X; if
     you're from elsewhere, you'll need to catch up on…"*

**Pass condition:** No sentences in any episode body match patterns 1–3 above.

---

## Check R2 — National-Context Assumptions to Flag (Non-critical)

Flag scenarios or data examples that embed a specific national context without
acknowledging it, making the content inaccessible or alienating to learners from
other countries.

**Common patterns:**

| Pattern | Example | Better alternative |
|---------|---------|-------------------|
| US government IDs | Social Security Numbers, ZIP codes | Generic ID fields, postal codes |
| UK-specific | National Insurance numbers, postcodes | Generic identifiers |
| US financial | Checking/savings account routing numbers, FICO scores | Generic account IDs |
| US legal/civic | Specific US federal agencies as the only example institution | "a government agency" or name the country |
| Phone number formats | US-only `(555) 555-5555` format with no caveat | International E.164 format, or name the convention |
| Date formats | MM/DD/YYYY with no caveat | ISO 8601 (YYYY-MM-DD), or name the convention |

**Pass condition:** Any scenario using national-context data either (a) uses
generic/international forms, or (b) explicitly names the national context so
learners understand it is illustrative.
