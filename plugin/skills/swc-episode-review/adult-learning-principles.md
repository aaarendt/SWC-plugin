ADULT LEARNING PRINCIPLES FOR EPISODE REVIEW
Reference document for swc-episode-review

Sources: Knowles et al. (2015), Sweller (1988), Kolb (1984),
Procida (2017/2023 — Diátaxis), Merrill (2002)

────────────────────────────────────────
SECTION 1 — SELF-CONTAINMENT
Knowles: adults learn from tasks, not subjects
────────────────────────────────────────
Every concept applied in an episode must be one of:
  (a) explicitly taught within this episode, or
  (b) listed in options.prerequisites and taught in a prior episode

An episode is NOT self-contained if:
  - it uses a term without defining it (and the term isn't a named prerequisite)
  - an exercise requires knowledge the teaching section never covered
  - a step in a demonstration depends on a tool or concept introduced nowhere

The episode's opening questions (options.questions) must be answerable
by the end of the episode without going outside it.

────────────────────────────────────────
SECTION 2 — COGNITIVE LOAD
Sweller: working memory is the bottleneck
────────────────────────────────────────
Three load types to check:

INTRINSIC LOAD — complexity inherent to the material
  - Is the concept genuinely this complex, or is it presented as more
    complex than it needs to be?
  - Beginner episodes should introduce one new concept per section,
    not stack multiple abstractions in sequence.

EXTRANEOUS LOAD — complexity caused by poor presentation
  WARNING SIGNS in teaching content:
    - Steps presented out of order
    - Jargon introduced before it's needed
    - Multiple new terms defined in a single paragraph
    - Code examples that include concepts not yet introduced
    - Exercises that require learners to hold more than ~4 new items
      in working memory simultaneously

GERMANE LOAD — useful mental effort that builds durable schemas
  GOOD SIGNS:
    - Exercises require the learner to apply, not just reproduce
    - Teaching narrative explains WHY, not just HOW
    - Examples connect to prior knowledge ("this is like X you already know")

────────────────────────────────────────
SECTION 3 — ANDRAGOGY (ADULT MOTIVATION)
Knowles: adults need relevance and autonomy
────────────────────────────────────────
Adults engage when they can answer: "Why does this matter to me?"

Check that:
  - At least one learning objective connects to a task the learner
    will actually perform (not "know about X" — "do X in situation Y")
  - The episode's opening questions frame a real problem, not an
    abstract concept
  - Exercises use realistic scenarios (not toy examples disconnected
    from the domain)
  - The episode respects prior experience: it does not re-teach
    concepts listed in options.prerequisites or entry requirements

────────────────────────────────────────
SECTION 4 — EXPERIENTIAL LEARNING CYCLE
Kolb: concrete → reflect → abstract → apply
────────────────────────────────────────
A complete episode should move learners through:

  1. CONCRETE EXPERIENCE — the learner does something first, or
     sees a real example before theory is introduced
  2. REFLECTIVE OBSERVATION — the teaching narrative explains what
     happened and why it matters
  3. ABSTRACT CONCEPTUALIZATION — the concept is named and generalised
  4. ACTIVE EXPERIMENTATION — the exercise asks the learner to apply
     the concept in a new situation

Episodes that begin with abstract definitions before any concrete
example violate this sequence.

Shorthand check: "Does the learner encounter a concrete case BEFORE
the general rule is stated?" If no, flag it.

────────────────────────────────────────
SECTION 5 — DIÁTAXIS FRAMEWORK
Procida: each content type serves a different need
────────────────────────────────────────
Diátaxis identifies four distinct content modes. Mixing them in a
single section creates cognitive friction. An episode may contain
sections of different types, but each section should be clearly
one type.

TUTORIAL (learning-oriented)
  Purpose: guide the learner through a structured experience so
           they acquire a skill by doing
  Characteristics:
    - The learner follows explicit steps
    - Success is defined by completing the steps, not by the
      real-world usefulness of the output
    - The instructor controls what happens at every point
    - Steps are safe to fail: errors are anticipated and handled
    - Progress is visible and concrete at each step
  VIOLATION SIGNS:
    - Tutorial steps assume decisions the learner hasn't been
      taught to make yet
    - Tutorial section jumps to explanation without completing
      the current task
    - Learner is expected to produce something useful rather than
      something instructional

HOW-TO GUIDE (task-oriented)
  Purpose: help a competent practitioner accomplish a specific goal
  Characteristics:
    - Assumes the learner already has the foundational skill
    - Skips setup and explanation; jumps to the steps
    - Describes the real-world task, not a training exercise
  NOTE: How-to content in a beginner episode is often a mismatch.
  Flag if a section assumes competence the episode hasn't built.

REFERENCE (information-oriented)
  Purpose: describe the machinery accurately and completely
  Characteristics:
    - Neutral, factual, structured
    - No narrative; no guidance on what to do
    - Appropriate in cheat-sheets, parameter lists, API descriptions
  NOTE: Extended reference sections within a teaching episode
  usually indicate the content belongs in a separate resource.
  Flag reference passages longer than a short table or list.

EXPLANATION (understanding-oriented)
  Purpose: illuminate a concept; discuss alternatives; give context
  Characteristics:
    - Does not guide action; does not describe machinery
    - Answers "why" and "how does this fit the bigger picture"
    - Appropriate in brief callout blocks or after a tutorial section
  NOTE: Long explanation sections in the middle of a teaching
  narrative can interrupt the learning flow. Flag if explanation
  exceeds ~25% of the teaching section without a tutorial or
  application section following it.

MIXING ANTI-PATTERN
  The most common mixing problems in workshop episodes:
    - Starting with explanation before any concrete experience
      (violates tutorial mode and Kolb's sequence)
    - Embedding reference material mid-tutorial without marking it
      as supplementary
    - Writing how-to steps that assume competence not yet established

────────────────────────────────────────
SECTION 6 — EXERCISE DESIGN
Merrill: problem-centred instruction
────────────────────────────────────────
Effective exercises:
  - Present a whole problem, not an isolated sub-skill in isolation
  - Are solvable using ONLY knowledge from this episode and named
    prerequisites — nothing else
  - Require the learner to make at least one non-trivial decision
    (not just copy a pattern from the teaching section)
  - Have a solution that is checkable by the learner without
    needing the instructor present
  - Are scoped to fit within options.exercises minutes
    (rough heuristic: a motivated learner reads ~200 wpm and
    types ~40 wpm; factor in thinking time at 2–3× the execution
    time for novel tasks)

Challenge blocks that are essentially "re-run the teaching example
with different inputs" are NOT adequate exercises — they test
recall, not application.

────────────────────────────────────────
SECTION 7 — TIMING REALISM
Practical heuristics for episode review
────────────────────────────────────────
Teaching section (options.teaching minutes):
  - Count the distinct concepts introduced
  - Allow ~5–8 min per concept for a beginner audience (definition +
    example + one question answered)
  - Add ~3 min per live demonstration or code walkthrough
  - If the section's content implies more time than options.teaching
    allows, flag it

Exercises section (options.exercises minutes):
  - A single well-scoped challenge with a solution takes ~10–20 min
    for a beginner on novel material
  - Multiple challenges in a single episode's exercise block risk
    exceeding the time budget
  - If the written challenges appear to require more time than
    options.exercises, flag it

Frontmatter consistency:
  - options.teaching + options.exercises should sum to the episode's
    slot allocation in outline/plan.md (if available)
  - Flag any discrepancy > 10 minutes

────────────────────────────────────────
CITATIONS
────────────────────────────────────────
Anderson, L. W., & Krathwohl, D. R. (Eds.). (2001). A taxonomy for
  learning, teaching, and assessing. Longman.
  [See also: plugin/skills/blooms-verbs.md]

Kolb, D. A. (1984). Experiential learning: Experience as the source
  of learning and development. Prentice Hall.

Knowles, M. S., Holton, E. F., & Swanson, R. A. (2015). The adult
  learner: The definitive classic in adult education and human
  resource development (8th ed.). Routledge.

Merrill, M. D. (2002). First principles of instruction.
  Educational Technology Research and Development, 50(3), 43–59.

Procida, D. (2017). Diátaxis documentation framework.
  https://diataxis.fr
  [Tutorial theory: https://diataxis.fr/tutorials/]

Sweller, J. (1988). Cognitive load during problem solving: Effects
  on learning. Cognitive Science, 12(2), 257–285.
