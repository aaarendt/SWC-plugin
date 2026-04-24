GENERATIVE AI TEACHING REFERENCE
Reference document for skills operating under workshop_type: genAI

This file applies when `event.workshop_type: genAI` is set in workshop-config.yaml.
It does NOT apply to deterministic AI/ML topics. See Section 1 for the distinction.

────────────────────────────────────────
SECTION 1 — WHAT workshop_type: genAI MEANS
And what it does NOT mean
────────────────────────────────────────
workshop_type: genAI applies when the workshop teaches learners to USE large language
models as tools in their research or software development workflows — specifically the
skills of:
  - Writing effective prompts to accomplish a task
  - Navigating stochastic, variable outputs
  - Critically evaluating and verifying AI-generated code or text
  - Iterating on prompts when initial outputs are unsatisfactory
  - Deciding when to trust an output and when to push back or verify

workshop_type: genAI does NOT apply to deterministic AI/ML topics such as:
  - Training or using neural networks (PyTorch, TensorFlow, JAX)
  - Classical machine learning (scikit-learn decision trees, random forests, SVMs)
  - Statistical modelling or model evaluation
  - Computer vision pipelines, NLP preprocessing, or embedding models as components

If the learner's task produces a deterministic, reproducible output given the same
inputs, it is NOT a genAI workshop. Use workshop_type: traditional (the default).

The practical test: "Will two learners following the same instructions get the same
output?" If yes → traditional. If no → genAI.

────────────────────────────────────────
SECTION 2 — EXERCISE DESIGN FOR NON-DETERMINISTIC OUTPUTS
Acceptance criteria replace canonical solutions
────────────────────────────────────────
Traditional SWC exercises have a solution block: a single correct answer the learner
can compare against. This breaks down for genAI exercises because two learners
following the same prompt receive different outputs — both may be correct.

REPLACE the canonical solution with ACCEPTANCE CRITERIA:
  - What must the output DO (not what must it look like)?
  - What test, check, or criterion can the learner apply themselves?
  - Example: "Your function should handle missing values without raising an error.
    Test it by passing a DataFrame with one NaN column — does it return cleanly?"

NEVER write a genAI exercise that only says "prompt the AI to do X" with no
verification step. Learners cannot determine whether they succeeded.

RECOMMENDED EXERCISE PATTERN — Explore–Compare–Debrief:

  1. EXPLORE (individual)
     Learners attempt the task with their own prompt. No prescribed wording.
     Time-box this strictly — 5–10 minutes maximum.

  2. COMPARE (pairs or small groups)
     Learners share outputs with a neighbour. Guided questions:
       - "What did your outputs have in common?"
       - "Where did they differ? Why might that be?"
       - "Does each output meet the acceptance criteria?"
     This step surfaces variability as a pedagogical feature, not a problem.

  3. DEBRIEF (whole class)
     Learners report back one finding each — a variation, a failure mode, a surprise.
     The instructor then demonstrates their own anchor prompt.

  4. ANCHOR DEMO (instructor)
     The instructor's demo is NOT "the right answer" — it is one well-reasoned approach
     shown AFTER learners have their own experience to compare against.
     Kolb's rationale: learners have a concrete experience first, so the instructor's
     version maps onto existing schema rather than being copied blindly.
     The comparison IS the learning, not the copying.

WHY THIS ORDERING MATTERS (Kolb's experiential cycle):
  - If the instructor demos first, learners copy without understanding
  - If learners explore first, the instructor's demo becomes a reference point
    for reflection: "Here's why I phrased it this way; here's what I'd do differently
    from some of your approaches; here's a failure mode I want to show you"

────────────────────────────────────────
SECTION 3 — FORMATIVE ASSESSMENT WITHOUT CANONICAL ANSWERS
Assessing judgment, not correctness
────────────────────────────────────────
Standard formative assessment (MCQ with diagnostic distractors, predict-then-verify)
assumes a single correct answer. For genAI content, the skill being assessed is
JUDGMENT — can the learner evaluate whether an output is acceptable?

SHIFT THE ASSESSMENT QUESTION from:
  "Is your output correct?" (unanswerable without canonical answer)
to:
  "Can you explain WHY your output is acceptable or not?"

PRACTICAL FORMATIVE TECHNIQUES:

  Criteria check-in (1 min):
    Instructor reads the acceptance criteria aloud. Learners raise hands or use
    sticky notes: "Does your output meet this criterion? Yes / No / Unsure."
    No canonical output required. Progress is measured by criteria, not convergence.

  Neighbour comparison (2 min):
    "Find one meaningful difference between your output and your neighbour's.
    Is one better? Why?" This activates evaluation skills without needing a gold standard.

  Failure mode identification (3 min):
    Instructor shows a plausible-but-wrong AI output (pre-prepared).
    "What's wrong with this? How would you catch it?"
    Tests critical evaluation without exposing learner outputs.

  Explain-the-prompt (1 min):
    "In one sentence, explain WHY you wrote your prompt the way you did."
    Targets metacognitive awareness — not what they got, but why they asked for it.

────────────────────────────────────────
SECTION 4 — CLASSROOM MANAGEMENT FOR DIVERGENT LEARNER STATES
Every learner has a different codebase after each exercise
────────────────────────────────────────
In a traditional SWC live-coding session, the instructor checks progress by asking
"Does everyone have X on their screen?" This fails for genAI workshops — every learner
has a different output and a different codebase.

REPLACE state-convergence checks with criteria-convergence checks:
  NOT: "Does everyone have the same function as me?"
  BUT: "Does everyone's function handle missing values without raising an error?"

PACING IMPLICATIONS:
  - Do not wait for a canonical output before moving on
  - Move on when the MAJORITY can answer the criteria check positively
  - Learners who are behind can be supported by helpers using the acceptance criteria,
    not by comparing to a solution block

REPORT-BACK FACILITATION (the third step of Explore–Compare–Debrief):
  - Call on 3–4 learners to share ONE finding (variation, failure mode, surprise)
  - Do not adjudicate "who got it right" — instead ask "what does this difference tell us?"
  - The instructor's anchor demo follows the report-back and answers the question:
    "Here is one well-reasoned approach and here's why I made the choices I made"
  - The anchor demo sets a REFERENCE POINT, not a required destination

INSTRUCTOR MINDSET:
  Divergent outputs are not a classroom management problem — they are evidence of
  the core lesson: LLMs produce variable outputs and judgment is required to evaluate them.
  A room full of identical outputs would indicate learners are copying, not prompting.

────────────────────────────────────────
SECTION 5 — CONTENT SHELF LIFE
Tool-specific details expire; principles persist
────────────────────────────────────────
LLM tool interfaces, API names, model versions, pricing, and rate limits change
frequently. Content written today may have incorrect details in 6–12 months.

DISTINGUISH between two content types:

  PRINCIPLES (long shelf life — write into episode teaching content):
    - How to specify context in a prompt
    - When to break a task into smaller prompts
    - How to verify AI-generated code
    - Why LLMs produce variable outputs
    - How to iterate on a prompt when the first result is poor

  TOOL-SPECIFIC DETAILS (short shelf life — push to instructor guide placeholders):
    - Which model to use and at what cost
    - Interface screenshots or menu paths
    - API endpoint names or SDK method signatures
    - Rate limit values or free-tier allowances
    - Account creation steps

FLAG tool-specific content in episode briefs with:
  <!-- SHELF LIFE: This detail (e.g. model name, pricing) may change. Review before delivery. -->

The instructor guide's AI Tool Access checklist (see instructor guide SKILL.md) is the
appropriate place for tool-specific setup instructions. Keep episode content at the
principles level.

────────────────────────────────────────
SECTION 6 — BACKWARD DESIGN FOR genAI WORKSHOPS
Terminal outcomes must include verification, not just task completion
────────────────────────────────────────
The most common backward design failure in genAI workshops:

  WEAK terminal outcome: "Participants will be able to use AI tools to write code"
  STRONG terminal outcome: "Participants will be able to use AI tools to write code
    AND verify that the generated code is correct for their use case"

The weak version treats AI use as a procedural skill (invoke tool, receive output, done).
The strong version treats it as a judgment skill (invoke tool, evaluate output, iterate
or verify, then use).

EVERY genAI episode's objectives must include at least one item at the EVALUATE or
ANALYZE level of Bloom's Revised Taxonomy:
  - "Evaluate whether an AI-generated function handles edge cases correctly"
  - "Analyze the difference between two AI outputs and select the more appropriate one"
  - "Critique a prompt for specificity and revise it to reduce output variability"

NOT sufficient on their own (these must be paired with evaluation):
  - "Apply AI tools to write a data cleaning function" (Apply level only)
  - "Use an LLM to generate test cases" (Apply level only)

OPENING QUESTIONS for genAI episodes must frame the problem in terms of a workflow
the learner already uses. See Section 7 (Workflow Contrast) for how to do this.

────────────────────────────────────────
SECTION 7 — WORKFLOW CONTRAST PATTERN
Anchoring new workflows in what learners already know
────────────────────────────────────────
Every genAI episode should open by naming the workflow the learner currently uses,
then showing how the LLM-assisted version changes it:

  BEFORE: "I'd search Stack Overflow for 'pandas drop na rows', scan the top answers,
           adapt the accepted answer to my column names, and test it."
  AFTER:  "I prompt the LLM with my specific DataFrame context, evaluate the output
           against my acceptance criteria, and verify it handles my edge cases."

WHY THIS WORKS — Sweller's germane load:
  Adults map new information onto existing schema. If the new workflow is presented
  in isolation, learners must build entirely new mental scaffolding — high cognitive load.
  If it is presented as a variation of something they already do, the new elements
  (prompt construction, output evaluation, iteration) attach to existing knowledge.
  The contrast makes the differences legible rather than overwhelming.

THE CONTRAST MUST BE HONEST ABOUT TRADE-OFFS:
  Do not frame AI tools as straightforwardly better. The honest version:

  Stack Overflow / documentation:
    + Community-vetted; answers are reviewed and upvoted
    + Stable; the same answer is there next week
    - General; you adapt it to your context yourself
    - Slow for highly specific tasks

  LLM-assisted:
    + Fast; tailored to your specific context and data
    + Can synthesize across multiple concepts at once
    - Plausible but unverified; requires you to check correctness
    - Variable; the same prompt gives a different answer tomorrow

  This framing directly motivates the verification and critical evaluation objectives
  in Section 6. Learners who understand WHY verification is required will do it.
  Learners who were told "AI is great" will skip it.

INSTRUCTOR APPLICATION — Workflow Contrast Narration in the anchor demo:
  After the Explore–Compare–Debrief report-back, before showing the anchor prompt:
    "Before I show you what I'd do — here's what I would have done a few years ago...
    [describe the Stack Overflow / docs workflow]
    Here's what I do now, and here's what I still do the same way..."
  This narration belongs in the Instructor Prompt Playbook section of the instructor
  guide (see swc-instructor-guide SKILL.md) so it is consistent across deliveries.
