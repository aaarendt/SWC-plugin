CARPENTRIES LESSON DESIGN PRINCIPLES
Reference document for swc-event-orchestrator (and other skills that shape episode design)

Source: The Carpentries Lesson Development Training
https://carpentries.github.io/lesson-development-training/

────────────────────────────────────────
SECTION 1 — BACKWARDS DESIGN
Start from what learners must be able to DO
────────────────────────────────────────
Design the workshop in reverse order:

  1. Define the terminal learning outcomes first — specific, observable tasks
     learners will be able to perform at the end of the event
  2. Design assessments that confirm learners can perform those tasks
  3. Select and sequence content that prepares learners for those assessments

PRACTICAL CONSEQUENCES FOR EPISODE SELECTION:
  - An episode belongs in the schedule only if its objectives contribute
    directly to a terminal outcome
  - Content that is interesting but does not serve a terminal outcome is a
    cut candidate, not an addition
  - The workshop goal statement in workshop-config.yaml drives selection;
    episode titles and descriptions do not

ANTI-PATTERN: Adding topics because they are "foundational" or "important"
without tracing them forward to a terminal outcome. If an episode cannot be
linked to something learners will do, cut it.

────────────────────────────────────────
SECTION 2 — CONCEPT MAPS
Visualise prerequisite knowledge before sequencing
────────────────────────────────────────
A concept map connects terms with labelled relationships:

  term A ──[relationship]──▶ term B

Before sequencing episodes, sketch (mentally or on paper) the concept map
for the workshop domain:
  - Nodes = key concepts, tools, or skills learners must acquire
  - Edges = relationships: "requires", "enables", "is used with", "produces"

USE CONCEPT MAPS TO:
  - Identify prerequisite chains: if node B requires node A, the episode
    covering A must come before the episode covering B
  - Detect hidden prerequisites: edges that point to concepts not covered
    in any selected episode indicate prerequisite gaps
  - Spot over-crowded episodes: a single episode that covers 6+ nodes
    with many edges between them is a cognitive-load risk; consider splitting

PRACTICAL LIMIT: Working memory holds ~7 items. Episodes covering more than
5–7 distinct concepts (nodes) are almost always too dense for one slot.

────────────────────────────────────────
SECTION 3 — FORMATIVE ASSESSMENT
Check understanding during teaching, not only at the end
────────────────────────────────────────
Formative assessment is any activity that reveals whether learners have
understood a concept well enough to proceed — before the end of the episode.

Types used in Carpentries workshops:
  - Multiple-choice questions with diagnostic distractors
    (each wrong answer maps to a specific misconception)
  - Faded examples (code with blanks that the learner fills in)
  - Predict-then-verify (learner predicts output before running code)
  - Live coding check-ins (instructor pauses and asks learners to explain)

IMPLICATIONS FOR EPISODE DESIGN:
  - Each episode brief should signal at least one formative check point
    in the teaching section — not only a final exercise block
  - Objectives should be specific enough that a 2-minute MCQ can confirm
    or deny whether the objective has been met
  - If an episode's objectives are too vague to write a diagnostic question
    for, the objectives need to be revised before the episode is scheduled

────────────────────────────────────────
SECTION 4 — EPISODE STRUCTURE RATIONALE
Why questions / objectives / keypoints exist
────────────────────────────────────────
The Carpentries episode structure is a deliberate pedagogical scaffold:

  options.questions (opening priming questions)
    Purpose: activate prior knowledge and set expectation
    Design rule: questions should be answerable only after completing the
    episode — not before. They frame what the learner will be able to do,
    not what they already know.
    Failure mode: questions that learners can already answer (no motivation
    to engage) or questions that are never answered by the content.

  options.objectives (learning objectives)
    Purpose: communicate the measurable outcomes for the episode
    Design rule: each objective must begin with an action verb from
    Bloom's Revised Taxonomy (see plugin/skills/blooms-verbs.md) at the
    appropriate cognitive level for the audience.
    Failure mode: vague verbs ("understand", "appreciate", "learn about")
    that cannot be assessed — these signal an objective that was never
    operationalised into a task.

  options.keypoints (closing synthesis)
    Purpose: help learners consolidate what they just experienced into
    transferable knowledge
    Design rule: keypoints should be statements the learner can now make
    confidently — not restatements of the objectives.
    Failure mode: keypoints that merely restate the episode title or repeat
    objectives word-for-word add no consolidation value.

DESIGN SEQUENCE FOR EACH EPISODE:
  1. Write the objectives first (what will learners be able to DO?)
  2. Write the questions (what problem do those objectives solve?)
  3. Design the exercise (does it require demonstrating each objective?)
  4. Write the keypoints last (what can the learner now say they know?)
  5. Plan the teaching content to bridge questions → exercise → keypoints

────────────────────────────────────────
SECTION 5 — LEARNER PROFILES
Connect episode design to the audience
────────────────────────────────────────
A learner profile describes a representative participant:
  - prior experience with the tools and domain
  - what they want to accomplish
  - what barriers they face

USE LEARNER PROFILES TO:
  - Calibrate the assumed prior knowledge in episode prerequisites
  - Identify which entry_requirements.not_assumed items need extra setup time
  - Evaluate whether opening questions will activate real prior knowledge or
    just expose gaps that demotivate learners
  - Flag exercises that are realistic for the learner profile vs exercises
    that assume a professional context the learner doesn't have

If workshop-personas.md is present in the project directory, it defines
the learner profiles for this workshop. Cross-reference personas when:
  - Setting audience level in episode options.audience
  - Drafting opening questions (would this person actually ask this?)
  - Scoping exercises (would this person encounter this task in practice?)

────────────────────────────────────────
SECTION 6 — EPISODE TIME ALLOCATION
Carpentries guidance on pacing
────────────────────────────────────────
Carpentries experience across thousands of workshops:
  - A 60-minute episode is close to the upper limit for sustained attention
    without a break or major activity shift
  - The 3:1 teaching-to-exercise ratio (45 min teaching / 15 min exercise)
    is a minimum exercise allocation for a skill-building episode; applied
    episodes warrant 1:1 or even higher exercise proportion
  - Instructors consistently underestimate how long live coding takes:
    add ~20% to any time estimate that includes instructor-led code demos
  - The last 5 minutes of any slot are effectively lost to wrap-up and
    transition; do not schedule content that requires the full slot time

IMPLICATIONS FOR EPISODE BRIEFS:
  - options.teaching + options.exercises should leave a ~5 min buffer
    within the slot allocation
  - Episodes with more than one live coding demonstration in the teaching
    section should have options.teaching set conservatively
  - If an episode has options.exercises < 10 min, the exercise is almost
    certainly under-scoped for meaningful practice

────────────────────────────────────────
CITATION
────────────────────────────────────────
The Carpentries. (2024). The Carpentries Lesson Development Training.
  https://carpentries.github.io/lesson-development-training/
