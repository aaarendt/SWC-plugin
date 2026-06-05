# SWC Plugin

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) plugin that
provides AI-assisted skills for designing and producing
[Software Carpentry](https://software-carpentry.org/)-style workshops.
Skills are invoked as slash commands inside a workshop project directory and
guide you through a 9-stage pipeline — from audience analysis through rendering
a final lesson site.

> **Marketplace status:** This plugin is not yet listed in any Claude Code
> plugin registry. Installation is manual (see below).

---

## Prerequisites

| Requirement | Notes |
|---|---|
| [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code/overview) | `npm install -g @anthropic-ai/claude-code` |
| Anthropic account | Any plan that includes Claude Code access |
| Git | To clone this repo |

---

## Installation

### 1. Clone this repository

```bash
git clone https://github.com/aaarendt/SWC-plugin.git
```

### 2. Link the plugin into your workshop project

Each workshop lives in its own directory. Copy or symlink the `plugin/`
directory from this repo into your workshop project root:

```bash
# Option A — symlink (recommended: picks up updates automatically)
cd /path/to/my-workshop
ln -s /path/to/SWC-plugin/plugin plugin

# Option B — copy (no ongoing dependency on the cloned repo)
cp -r /path/to/SWC-plugin/plugin /path/to/my-workshop/plugin
```

After this step your workshop directory should look like:

```
my-workshop/
  plugin/                       ← from this repo
    .claude-plugin/
      plugin.json
    WORKFLOW.md
    skills/
      swc-workshop-personas/
      swc-event-orchestrator/
      swc-repo-scaffold/
      ...
  topic-inventory.md            ← you create this (see Stage 1)
```

### 3. Start Claude Code in your workshop directory

```bash
cd /path/to/my-workshop
claude
```

Claude Code will detect the `plugin/` directory. Skills are then available
as slash commands in the session.

> **Note:** `plugin/.claude-plugin/plugin.json` is currently a stub — formal
> auto-registration of skills as slash commands via this file is not yet wired
> up. In practice, invoke a skill by typing its slash command (e.g.
> `/swc-event-orchestrator`) and Claude Code will read the corresponding
> `SKILL.md` and execute the workflow.

---

## Available Skills

Run these slash commands from a Claude Code session opened in your workshop
project directory.

| Command | Stage | What it produces |
|---|---|---|
| `/swc-workshop-personas` | 0 | `workshop-personas.md` — structured audience profiles |
| `/swc-event-orchestrator` | 1 | `outline/plan.md`, `outline/episodes/`, `outline/cut-topics.md` |
| `/swc-repo-scaffold` | 2 | Full lesson repo with scaffolded episode files |
| `/swc-episode-review <file>` | 4 | Per-episode pedagogical review notes |
| `/swc-narrative-review` | 5 | `outline/narrative-review.md` — cross-episode coherence report |
| `/swc-equity-review` | 6 | Equity and inclusion review notes |
| `/swc-instructor-guide` | 7 | `instructor-guide.md` |
| `/swc-jupyter-book` | 8 | Rendered lesson site |
| `/swc-digital-accessibility-review <path> [source.md]` | 9 | Accessibility review notes |

Stage 3 (content writing) has no dedicated skill — see
[`plugin/WORKFLOW.md`](plugin/WORKFLOW.md) for guidance.

---

## Detailed Usage

See [`plugin/WORKFLOW.md`](plugin/WORKFLOW.md) for the complete end-to-end
pipeline: what each stage does, what it requires as input, and how to iterate
on outputs before moving to the next stage.

---

## Repository Structure

```
plugin/
  .claude-plugin/plugin.json       # Plugin registration stub
  WORKFLOW.md                      # End-to-end pipeline documentation
  skills/
    blooms-verbs.md                # Bloom's Revised Taxonomy verb list (shared)
    carpentries-lesson-design.md   # Backwards design and formative assessment reference
    genai-teaching-reference.md    # GenAI teaching principles (used when workshop_type: genAI)
    swc-workshop-personas/         # Stage 0
    swc-event-orchestrator/        # Stage 1
    swc-repo-scaffold/             # Stage 2
    swc-episode-review/            # Stage 4
    swc-narrative-review/          # Stage 5
    swc-equity-review/             # Stage 6
    swc-instructor-guide/          # Stage 7
    swc-jupyter-book/              # Stage 8
    swc-digital-accessibility-review/  # Stage 9
```

Each skill directory contains a `SKILL.md` — the specification Claude reads at
invocation time. Supporting reference files (schemas, vocabulary lists, etc.)
live alongside the `SKILL.md` in the same directory.

---

## Contributing

Skills follow a conventions described in [`CLAUDE.md`](CLAUDE.md). New skills
are tracked as GitHub issues and developed through research → plan → implement
documents in `.agents/`.

