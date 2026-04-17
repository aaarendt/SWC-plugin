# Skill: swc-instructor-guide

**Status:** Placeholder — not yet implemented.

**Purpose:** Generates a complete instructor guide for the workshop — timing guidance,
facilitation notes, anticipated learner questions and misconceptions, and notes on
where to slow down or speed up based on room energy. Written for a human facilitator
who may not be the same person who designed the curriculum.

**Why this matters:** The episode briefs and scaffolded content tell instructors
WHAT to teach. The instructor guide tells them HOW to teach it: where the
conceptual sticking points are, what live demos work well, what to do when the
room is confused, and how to adapt pacing for different audience backgrounds.
This is especially important when a curriculum is reused across multiple deliveries
with different instructors.

**Expected inputs:**
- All episode `.md` files (for content and timing)
- `workshop/plan.md` (for day arcs and facilitation buffer notes)
- `workshop-personas.md` if available (for anticipated learner backgrounds and concerns)
- `workshop/cut-topics.md` (so instructors know what questions to expect about
  topics that aren't covered, and how to redirect to Part 2 where applicable)

**Expected output:** An `instructor-guide.md` file covering:
- Overall workshop narrative and pedagogical intent
- Per-episode facilitation notes: timing guidance, common misconceptions,
  suggested live demos, discussion prompts, signs the room is lost
- Day-level pacing notes: how to use buffer time on Days 1–2, what to cut
  if running behind on Days 3–4
- Frequently anticipated questions with suggested responses
- Notes on domain adaptation (what to change for a geoscience vs. social science audience)
- Setup and logistics checklist

**Position in pipeline:** Runs after narrative review and before final rendering.
Can be regenerated for each delivery if `workshop-personas.md` changes.
