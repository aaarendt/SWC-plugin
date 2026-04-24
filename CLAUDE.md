# SWC Plugin — Claude Code Context

This repo is a Claude Code plugin that provides AI-assisted skills for designing
and producing Software Carpentry workshops. Skills are invoked as slash commands
within a workshop project directory.

---

## Repo Structure

```
plugin/
  .claude-plugin/plugin.json     # plugin registration (currently empty stub)
  WORKFLOW.md                    # end-to-end pipeline description
  skills/
    blooms-verbs.md              # Bloom's Revised Taxonomy verb list (shared reference)
    swc-event-orchestrator/      # Stage 1: design the workshop schedule
    swc-repo-scaffold/           # Stage 2: generate the lesson repo
    swc-episode-review/          # Stage 4: review individual episodes
    swc-narrative-review/        # Stage 5: cross-episode coherence review
    swc-equity-review/           # Stage 6: equity and inclusion review
    swc-digital-accessibility-review/  # Stage 7: accessibility review
    swc-instructor-guide/        # Stage 8: generate instructor guide
    swc-jupyter-book/            # Stage 9: render the lesson site
    swc-workshop-personas/       # Stage 0: define audience personas
.agents/                         # research, plan, and implement documents
```

Each skill directory contains a `SKILL.md` — the authoritative specification
that Claude reads at invocation time to know what to do. Some also contain
supporting reference assets (schemas, vocabulary files, etc.).

---

## The 9-Stage Pipeline

```
Stage 0  /swc-workshop-personas          → workshop-personas.md
Stage 1  /swc-event-orchestrator         → outline/plan.md, outline/episodes/, outline/cut-topics.md
Stage 2  /swc-repo-scaffold              → full lesson repo with scaffolded episode files
Stage 3  (content writing — no skill)
Stage 4  /swc-episode-review             → per-episode review report
Stage 5  /swc-narrative-review           → outline/narrative-review.md
Stage 6  /swc-equity-review              → equity review report
Stage 7  /swc-digital-accessibility-review → accessibility review report
Stage 8  /swc-instructor-guide           → instructor-guide.md
Stage 9  /swc-jupyter-book               → rendered lesson site
```

Skills run inside a workshop project directory, not inside this repo.

---

## Key Reference Files

| File | Purpose |
|---|---|
| `plugin/WORKFLOW.md` | Full pipeline narrative with stage-by-stage guidance |
| `plugin/skills/blooms-verbs.md` | Bloom's verbs for objective-writing; shared by orchestrator, scaffold, episode-review |
| `plugin/skills/swc-event-orchestrator/episode-brief-schema.md` | Canonical schema for episode `.md` files (frontmatter + body) |
| `plugin/skills/swc-event-orchestrator/workshop-config-schema.md` | Schema for `outline/workshop-config.yaml`; includes `workshop_type` field (traditional vs genAI) |
| `plugin/skills/swc-episode-review/adult-learning-principles.md` | Adult learning / Diátaxis reference for episode review checks |
| `plugin/skills/carpentries-lesson-design.md` | Carpentries backwards design, concept maps, formative assessment, pacing guidance |
| `plugin/skills/genai-teaching-reference.md` | GenAI teaching principles; read when `workshop_type: genAI` is set; covers Explore–Compare–Debrief pattern, non-deterministic exercise design, Workflow Contrast, and classroom management for divergent outputs |

---

## SKILL.md Conventions

All completed skills follow this structure:

```
# Skill: [name]

**Trigger:** /[skill-name]
**Purpose:** one-paragraph description

---

## Section 2 — Input / Parameter Collection
  - guard check: what to verify at invocation; what message to print and halt with if not met
  - confirmation prompt: display summary and wait for yes/no before writing anything

## Section 3 — Workflow Steps
  ### Step N: [name]
  - ordered steps; explicit about what to read, what to compute, what to write

## Section 4 — Output File Specifications
  - verbatim templates for every output file with [placeholder] syntax
  - one subsection per output file

## Section 5 — Constraints and Edge Cases
  - bullet list; each item names the condition and specifies exact behavior
  - never "handle gracefully" — always state what to print and whether to halt or continue
```

**Key conventions across all skills:**
- Always confirm with the user before writing any files
- On rerun, overwrite all generated files; never merge
- Specify every user-facing message as a literal block
- Never silently resolve conflicts — flag them explicitly and continue (or halt, as appropriate)
- Output file templates use `[placeholder]` syntax; omit optional fields entirely rather than writing empty values

---

## Episode File Format (consumed and produced by multiple skills)

Episode `.md` files have YAML frontmatter + fenced-div body:

```yaml
---
title: "..."
description: "..."     # ≤500 chars
label: "slug"          # lowercase-hyphenated; unique across workshop
tags: [stability-tier, topic-slug]

options:
  teaching: 45         # minutes
  exercises: 15        # minutes
  day: 1
  slot: "morning"      # morning | afternoon
  audience: "beginner" # beginner | intermediate | mixed
  objectives:          # 2–4 items; each opens with a Bloom's action verb
    - "..."
  questions:           # 2–3 priming questions
    - "..."
  keypoints:           # 2–4 takeaways
    - "..."
  prerequisites:       # optional; list of episode labels
    - "label"
  capstone_dependency: false
  stability_tier: "stabilizing"  # stabilizing | maturing | cutting-edge
---
```

Body uses fenced divs compatible with Workbench and MyST/Jupyter Book 2.0:
```
:::::: questions
:::::: objectives
::: prereq  (optional; only if prerequisites present)
## Teaching Content
## Exercises  (challenge/solution blocks)
:::::: keypoints
```

Full schema: `plugin/skills/swc-event-orchestrator/episode-brief-schema.md`

---

## Development Workflow

Each skill is tracked as a GitHub issue with: purpose, inputs, outputs,
out-of-scope items, reference material, and acceptance criteria.

**For well-specified issues** (inputs/outputs/criteria all defined):
skip `/research` and go straight to `/plan`. The issue is the research.

**For skills that share the same input format as an existing skill:**
reference the prior skill's SKILL.md rather than re-reading source files.

**Completed skills** (reference implementations for structure and conventions):
- `plugin/skills/swc-event-orchestrator/SKILL.md` — most complex; full pattern
- `plugin/skills/swc-repo-scaffold/SKILL.md` — simpler; good template

**Stub-only skills** (SKILL.md exists but is empty):
- swc-episode-review, swc-equity-review, swc-digital-accessibility-review,
  swc-narrative-review, swc-instructor-guide, swc-jupyter-book, swc-workshop-personas

Research and plan documents live in `.agents/` as:
- `.agents/research-<slug>.md`
- `.agents/plan-<slug>.md`
- `.agents/implement-<slug>.md`
