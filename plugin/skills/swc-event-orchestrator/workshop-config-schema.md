# Workshop Config Schema

This document defines the structure and rules for `workshop-config.yaml` — the file
a curriculum developer creates before invoking `/swc-event-orchestrator`.

The config file is the contract between the curriculum developer and the skill.
The skill never silently infers topic selections.

---

## Slug Derivation Rule

Topic slugs are derived mechanically from `####` heading text in `topic-inventory.md`:

1. Lowercase the full heading text
2. Replace spaces and `/` with hyphens
3. Strip all other punctuation (commas, apostrophes, parentheses, colons, etc.)
4. Collapse consecutive hyphens to one

**Examples:**

| Heading in `topic-inventory.md` | Derived slug |
|---|---|
| `#### How LLMs actually work` | `how-llms-actually-work` |
| `#### Tokens, cost, and practical economics` | `tokens-cost-and-practical-economics` |
| `#### Project-level context documents (CLAUDE.md, AGENTS.md)` | `project-level-context-documents-claudemd-agentsmd` |
| `#### The "Before / After" Pattern` | `the-before--after-pattern` |
| `#### Knowing when to stop` | `knowing-when-to-stop` |

A `###` section slug (e.g., `rag`, `context-engineering`) used in `exclude` or
`mention_only` targets **all** `####` headings beneath that section.

**Section slugs** are derived from `###` heading text using the same rule:

| `###` Heading | Section slug |
|---|---|
| `### Generative AI Tools and How They Work` | `generative-ai-tools-and-how-they-work` |
| `### Retrieval-Augmented Generation (RAG)` | `retrieval-augmented-generation-rag` |
| `### Context Engineering` | `context-engineering` |

---

## Full Annotated Example

```yaml
# outline/workshop-config.yaml — place in outline/ before invoking /swc-event-orchestrator

event:
  days: 5                  # required; total event duration in days
  hours_per_day: 6         # required; scheduled hours per day (including breaks)
  audience: beginner       # required; beginner | intermediate | mixed
  capstone: false          # optional; default false
  workshop_type: traditional  # optional; traditional (default) | genAI
                               # genAI = teaching LLM-assisted workflows (prompting, stochastic
                               # output evaluation, verification). NOT for deterministic AI/ML
                               # topics such as PyTorch, scikit-learn, or statistical modelling.
  topic_inventory: outline/topic-inventory.md  # optional; default "outline/topic-inventory.md"
  breaks:                  # optional; defaults: morning 30, lunch 60, afternoon 30
    morning: 30            # mid-morning break in minutes
    lunch: 60              # midday break in minutes; set to 0 automatically if hours_per_day ≤ 4
    afternoon: 30          # mid-afternoon break in minutes

  purpose:                 # optional; informs backward design and scoping decisions
    summary: >
      Part 1 of a two-part series. Introduces researchers to AI tools that already
      exist and can be applied to research workflows today — no customization required.
      Participants leave able to evaluate, use, and critically assess AI coding
      assistants in their own work.
    series_context: >
      Part 2 will cover customizing LLMs (fine-tuning, RAG, local models) to address
      limitations participants encounter after Part 1. Topics that belong to that
      track should be cut here or demoted to mention-only.
    out_of_scope: >
      Building or customizing AI systems, running local models, RAG pipelines, and
      advanced agent development. These are Part 2 material.

topics:
  # include: list of #### slugs to treat as candidates for the schedule.
  # If present, ONLY these slugs are candidates (stability filter still applies).
  # If absent, ALL #### topics from the inventory are candidates (minus exclude list).
  include:
    - how-llms-actually-work
    - landscape-of-ai-coding-tools
    - tokens-cost-and-practical-economics
    - evaluate-iterate-loop
    - verification-and-testing
    - version-control-as-safety-net
    - debugging-and-error-interpretation
    - why-context-is-everything
    - prompting-techniques
    - project-level-context-documents-claudemd-agentsmd
    - the-research-plan-implement-pattern

  # exclude: always cut these topics regardless of stability or fit.
  # Accepts #### slugs OR ### section slugs (cuts the entire section).
  exclude:
    - retrieval-augmented-generation-rag   # entire ### section
    - vendor-lockin-and-portability
    - knowing-when-to-stop

  # mention_only: include as a keypoint in a related episode, not as a standalone episode.
  # Accepts #### slugs OR ### section slugs.
  mention_only:
    - multi-agent-orchestration
    - local-model-deployment-for-individual-researchers

entry_requirements:
  # assumed: participants arrive with these skills.
  # Episodes whose primary purpose is teaching an assumed skill are demoted to mention-only.
  # Episodes that merely build on an assumed skill receive a ~25% reduced time estimate.
  assumed:
    - basic-python
    - command-line-basics
    - git-basics

  # not_assumed: explicit flags for skills that might otherwise be silently assumed.
  # Related episodes receive increased time estimates and a setup-time flag in plan.md.
  not_assumed:
    - any-ai-tool-experience
    - software-engineering-practices
```

---

## Field Reference

| Field | Required | Type | Notes |
|---|---|---|---|
| `event.days` | yes | integer | Total event days |
| `event.hours_per_day` | yes | integer | Scheduled hours per day, including breaks |
| `event.audience` | yes | enum | `beginner` \| `intermediate` \| `mixed` |
| `event.capstone` | no | boolean | Default `false` |
| `event.workshop_type` | no | enum | `traditional` (default) \| `genAI` — see vocabulary below |
| `event.topic_inventory` | no | path | Default `outline/topic-inventory.md` |
| `event.breaks.morning` | no | integer (min) | Default `30`; mid-morning break |
| `event.breaks.lunch` | no | integer (min) | Default `60`; set to `0` automatically if `hours_per_day` ≤ 4 |
| `event.breaks.afternoon` | no | integer (min) | Default `30`; mid-afternoon break |
| `event.purpose.summary` | no | string (YAML block) | Replaces the generic backward design goal in step 6; states what participants will be able to do by end of event |
| `event.purpose.series_context` | no | string (YAML block) | Explains how this event relates to other events in a series; informs which topics to defer |
| `event.purpose.out_of_scope` | no | string (YAML block) | Topics or capabilities explicitly out of scope; matching topics are cut with reason `scope-part-2` rather than `time-budget` |
| `topics.include` | no | slug list | If absent, all `####` topics are candidates |
| `topics.exclude` | no | slug list | Overrides `include`; accepts `###` or `####` slugs |
| `topics.mention_only` | no | slug list | Demotes to keypoint mention; accepts `###` or `####` slugs |
| `entry_requirements.assumed` | no | vocab list | Skills participants arrive with; affects topic pruning and time estimates |
| `entry_requirements.not_assumed` | no | vocab list | Skills that might otherwise be silently assumed; triggers setup-time flags |

---

## Entry Requirements — Controlled Vocabulary

The following values are recognized in `entry_requirements.assumed` and
`entry_requirements.not_assumed`. Any other value will cause the skill to halt
and report the unrecognized term.

| Value | Meaning |
|---|---|
| `basic-python` | Can read and run a Python script; understands functions and loops |
| `command-line-basics` | Can navigate directories and run commands in a terminal |
| `git-basics` | Can commit, push, and pull; understands what a repository is |
| `scientific-python` | Familiar with NumPy, pandas, and/or matplotlib at a basic level |
| `jupyter-notebooks` | Can open, run, and edit a Jupyter notebook |
| `any-ai-tool-experience` | Has used a chat AI interface (ChatGPT, Claude, etc.) at least once |
| `software-engineering-practices` | Familiar with testing, code review, and dependency management |

---

## workshop_type — Controlled Vocabulary

| Value | Meaning |
|---|---|
| `traditional` | Default. Standard SWC lesson: deterministic outputs, canonical solutions, live-coding convergence. Use for all topics where two learners following the same instructions produce the same result. |
| `genAI` | Workshop teaches LLM-assisted workflows: prompting, navigating stochastic outputs, critically evaluating and verifying AI-generated content. Use ONLY when the subject matter is using LLMs as tools. |

**genAI applies to:** Claude Code workflows, ChatGPT-assisted coding, GitHub Copilot use,
prompt engineering, AI-assisted data analysis where the learner is prompting a language model.

**genAI does NOT apply to:** PyTorch model training, scikit-learn pipelines, decision tree
classifiers, statistical modelling, NLP preprocessing, computer vision — even though these
are "AI" topics. They are deterministic and should use `traditional`.

**Practical test:** "Will two learners following the same steps get the same output?"
If yes → `traditional`. If no (because an LLM is involved) → `genAI`.

When `workshop_type: genAI` is set, the following skills apply modified behaviour:
- `swc-event-orchestrator` — reads `plugin/skills/genai-teaching-reference.md`; requires
  evaluation-level objectives; adds shelf-life note to `outline/plan.md`
- `swc-episode-review` — modifies Check C2; adds Check C4 (GenAI Output Verification)
- `swc-instructor-guide` — replaces "Suggested Demonstrations" with Instructor Prompt
  Playbook; adds Handling Divergent Outputs and Verification Checkpoints per episode;
  adds AI Tool Access section to Setup and Logistics checklist

---

## How Entry Requirements Affect the Schedule

| Scenario | Skill behavior |
|---|---|
| Episode's **primary purpose** is teaching an assumed skill | Demoted to `mention-only` — folded into a related episode's keypoints |
| Episode **builds on** an assumed skill | Teaching time reduced ~25%; setup scaffolding removed from episode brief |
| Skill listed in `not_assumed` | Related episodes flagged for increased time; `plan.md` notes required setup time |

All entry-requirement-driven decisions are recorded in `outline/plan.md` under
an "Entry Requirements" section for facilitator review.

---

## How `purpose` Affects the Schedule

| Field | Effect on skill behavior |
|---|---|
| `purpose.summary` | Used as the goal in backward design (step 6) instead of the generic question. The skill selects episodes that serve this specific outcome. |
| `purpose.series_context` | Informs which topics belong to a later event in a series. Topics matching the deferred scope are cut with reason `scope-part-2` rather than `time-budget`, making the cut list self-documenting for series planning. |
| `purpose.out_of_scope` | Any topic the skill identifies as matching this description is cut with reason `scope-part-2`. The match is semantic — the skill reads the description and applies judgment, not string matching. |

If `purpose` is absent, the skill applies generic backward design reasoning based on `audience` and the stability map.

---

## Time Budget Calculation

The skill computes usable instructional time as follows:

```
daily_breaks = morning + lunch + afternoon
  (lunch = 0 if hours_per_day ≤ 4)

usable_minutes_per_day = (hours_per_day × 60) − daily_breaks

total_usable_minutes = usable_minutes_per_day × days
```

**Example — 5-day workshop, 6 hours/day, default breaks:**
```
daily_breaks = 30 + 60 + 30 = 120 min
usable_per_day = (6 × 60) − 120 = 240 min
total = 240 × 5 = 1200 min (20 hours)
```

**Example — 1-day workshop, 4 hours/day, default breaks (half-day rule):**
```
daily_breaks = 30 + 0 + 30 = 60 min  (lunch skipped)
usable_per_day = (4 × 60) − 60 = 180 min
total = 180 × 1 = 180 min (3 hours)
```

The full calculation is printed in `outline/plan.md` so facilitators can verify.

---

## Starter Config Generation

If no `workshop-config.yaml` is present when `/swc-event-orchestrator` is invoked,
the skill will:

1. Collect `days`, `hours_per_day`, `audience`, and `capstone` interactively
2. Derive all `####` slugs from the current `topic-inventory.md`
3. Write a starter `workshop-config.yaml` with every slug listed under `topics.include`
4. Stop and ask the developer to review and edit the config before re-invoking

This ensures developers make an explicit, informed selection rather than receiving
a silently LLM-chosen subset.
