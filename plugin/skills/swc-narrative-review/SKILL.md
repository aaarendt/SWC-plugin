# Skill: swc-narrative-review

**Status:** Placeholder — not yet implemented.

**Purpose:** Reads all episode files in a completed workshop together and checks
for cross-episode coherence: callbacks to earlier episodes, foreshadowing of later
ones, consistent terminology and framing, and a narrative arc across the full event.

**Why this matters:** Individual episode review (`swc-episode-review`) checks each
episode in isolation. No single-episode review catches problems that only appear
at the workshop scale: terminology introduced in episode 3 used differently in
episode 9; a Day 4 callback to a Day 1 concept that was actually cut; an implicit
assumption in episode 7 that relies on episode 10 content.

**Expected inputs:**
- All episode `.md` files in `workshop/episodes/` (or the scaffolded repo equivalent)
- `workshop/plan.md` for the prerequisite chain and day arcs
- `workshop-personas.md` if available (checks that domain language is consistent
  across episodes, not just within them)

**Expected output:** A `workshop/narrative-review.md` report identifying:
- Terminology inconsistencies across episodes
- Broken or missing cross-episode callbacks and foreshadowing
- Days where the arc feels incoherent across episodes
- Prerequisites referenced in later episodes that are not in the schedule
- Suggested fixes for each finding (flagged as suggestions, not auto-applied)

**Position in pipeline:** Runs after all episodes have draft content, before equity
and accessibility review. Precedes final rendering.
