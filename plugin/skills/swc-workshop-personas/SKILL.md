# Skill: swc-workshop-personas

**Status:** Placeholder — not yet implemented.

**Purpose:** Produces structured audience persona profiles for a specific workshop
delivery, which downstream content-writing skills read to adapt language, examples,
and exercises to a particular research domain and career stage.

**Why this matters:** The same episode on "verification and testing" reads and
exercises differently for a geoscientist analyzing raster data versus a social
scientist coding survey analysis. Without persona context, content skills write
generically. With it, they can use domain-appropriate datasets, terminology, and
failure-mode examples.

**Expected inputs:**
- Domain(s) of the target audience (e.g. geoscience, social science, biomedicine)
- Career stage mix (grad students, postdocs, faculty, research staff)
- Assumed technical background (connects to `entry_requirements` in workshop-config.yaml)
- Institutional context if relevant (e.g. UW eScience, national lab, liberal arts college)

**Expected output:** A `workshop-personas.md` file in the project root with 2–4
persona profiles, each specifying: name, field, career stage, Python comfort level,
current AI tool usage, motivation for attending, primary concern or anxiety, and
what success looks like for them. These profiles are read by content-writing skills
to ground exercises and examples.

**Position in pipeline:** Runs after `swc-event-orchestrator`, before content writing.
Personas inform `swc-repo-scaffold` (instructional tone) and any future episode
content-writing skill (exercise datasets and domain examples).

**Reference:** See `topic-inventory.md` "User Personas" section for suggested persona
archetypes developed for the UW audience.
