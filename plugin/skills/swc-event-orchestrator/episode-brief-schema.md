# Episode Brief Schema

This document defines the canonical structure for episode brief files produced by
`swc-event-orchestrator` and consumed by `swc-repo-scaffold`. Every field listed
here must be present in every episode brief file unless marked optional.

The format uses Jupyter Book 2.0 / MyST Markdown. Pedagogical metadata (`teaching`,
`exercises`, `objectives`, `questions`, `keypoints`) appears at the top level to comply
with MyST's frontmatter validation rules. Scheduling and metadata fields remain in the
`options` block.

---

## YAML Frontmatter

```yaml
---
title: "Human-readable episode title"           # required; string
description: "1–2 sentence episode summary"     # required; string ≤500 chars
label: "episode-slug"                           # required; lowercase-hyphenated, unique across workshop
tags: [stability-tier, topic-area-slug]         # required; from controlled vocabulary below

teaching: 45            # required; integer minutes of instruction
exercises: 15           # required; integer minutes of hands-on practice

objectives:             # required; 2–4 items; each must open with a Bloom's action verb
  - "Apply the evaluate-iterate loop to review AI-generated code"
  - "Write tests for AI-generated functions"

questions:              # required; 2–3 items; priming questions displayed at episode start
  - "How do you know if AI-generated code is correct?"
  - "What makes testing more important when code is AI-generated?"

keypoints:              # required; 2–4 items; displayed at episode end
  - "Your scientific judgment is the quality gate, not the AI's confidence"
  - "Test AI code because you don't know where it cut corners"

options:
  day: 2                # required; integer 1–N
  slot: "morning"       # required; "morning" | "afternoon"
  audience: "beginner"  # required; "beginner" | "intermediate" | "mixed"
  prerequisites:        # optional; list of episode labels that must precede this one
    - "version-control-as-safety-net"
  capstone_dependency: false    # required; boolean — is this episode required for the capstone?
  stability_tier: "stabilizing" # required; one of: stabilizing | maturing | cutting-edge
---
```

---

## Field Reference

| Field | Required | Type | Constraints |
|---|---|---|---|
| `title` | yes | string | Human-readable; used as page heading |
| `description` | yes | string | ≤500 characters; used in navigation and previews |
| `label` | yes | string | Lowercase-hyphenated; must be unique across all episodes in the workshop |
| `tags` | yes | list | 1–2 items from controlled vocabulary below |
| `teaching` | yes | integer | Minutes; positive integer |
| `exercises` | yes | integer | Minutes; positive integer |
| `objectives` | yes | list | 2–4 items; each opens with a Bloom's Revised Taxonomy action verb |
| `questions` | yes | list | 2–3 items; priming questions for learners |
| `keypoints` | yes | list | 2–4 items; takeaways reinforced at episode end |
| `options.day` | yes | integer | 1-indexed; must be ≤ total event days |
| `options.slot` | yes | enum | `morning` or `afternoon` |
| `options.audience` | yes | enum | `beginner`, `intermediate`, or `mixed` |
| `options.prerequisites` | no | list | Labels of episodes that must precede this one |
| `options.capstone_dependency` | yes | boolean | True if this episode is required for the capstone |
| `options.stability_tier` | yes | enum | `stabilizing`, `maturing`, or `cutting-edge` |

---

## Controlled Vocabulary

### Stability tiers (`tags` and `options.stability_tier`)

| Value | Meaning |
|---|---|
| `stabilizing` | Concepts likely to remain relevant regardless of tool changes; teach with confidence |
| `maturing` | Category is stable, specifics are still evolving; teach the concept, hold the specifics loosely |
| `cutting-edge` | Rapidly changing; mention only, do not build curriculum around |

### Topic area slugs (`tags`)

Derived from `###` section headings in `topic-inventory.md`:

| Slug | Topic Area |
|---|---|
| `genai-tools` | Generative AI Tools and How They Work |
| `working-with-ai-code` | Working With AI-Generated Code |
| `when-not-to-use-ai` | When NOT to use AI |
| `context-engineering` | Context Engineering |
| `rag` | Retrieval-Augmented Generation (RAG) |
| `agents-mcp` | AI Agents, MCP, and Tool Use |
| `skills-plugins` | Agent Skills and Plugins |
| `reproducibility` | Reproducibility in an AI-Assisted World |
| `responsible-use` | Responsible Use, Ethics, and Institutional Practice |
| `team-workflows` | Collaborative and Team Workflows |

### Bloom's action verbs (`objectives`)

Use verbs from `plugin/skills/blooms-verbs.md`. Do NOT use: understand, know, learn,
appreciate, be aware of, become familiar with, gain knowledge of, be exposed to.

---

## Body Structure

After the YAML frontmatter, the episode brief body uses MyST admonition syntax.
The content placeholder is filled by `swc-repo-scaffold`.

```markdown
:::{admonition} Questions
:class: questions
- [from questions field]
:::

:::{admonition} Objectives  
:class: objectives
- [from objectives field]
:::

<!-- Episode content placeholder — filled by swc-repo-scaffold -->

:::{admonition} Key Points
:class: keypoints
- [from keypoints field]
:::
```

---

## Complete Example

```markdown
---
title: "Working With AI-Generated Code"
description: "The evaluate-iterate loop, testing, and version control as the core workflow for reviewing and trusting AI-assisted work."
label: "working-with-ai-generated-code"
tags: [stabilizing, working-with-ai-code]

teaching: 45
exercises: 15

objectives:
  - "Apply the evaluate-iterate loop to review AI-generated code for correctness"
  - "Write tests for a function produced by an AI coding assistant"
  - "Use git diffs to understand what the AI changed between iterations"

questions:
  - "How do you know if AI-generated code is actually correct?"
  - "What should you check before committing code an AI wrote?"

keypoints:
  - "Your scientific judgment is the quality gate, not the AI's confidence"
  - "Test AI code because you don't know where it cut corners"
  - "Git diffs are your audit trail for AI-assisted changes"

options:
  day: 2
  slot: morning
  audience: beginner
  prerequisites:
    - "version-control-as-safety-net"
  capstone_dependency: true
  stability_tier: "stabilizing"
---

:::{admonition} Questions
:class: questions
- How do you know if AI-generated code is actually correct?
- What should you check before committing code an AI wrote?
:::

:::{admonition} Objectives
:class: objectives
- Apply the evaluate-iterate loop to review AI-generated code for correctness
- Write tests for a function produced by an AI coding assistant
- Use git diffs to understand what the AI changed between iterations
:::

<!-- Episode content placeholder — filled by swc-repo-scaffold -->

:::{admonition} Key Points
:class: keypoints
- Your scientific judgment is the quality gate, not the AI's confidence
- Test AI code because you don't know where it cut corners
- Git diffs are your audit trail for AI-assisted changes
:::
```
