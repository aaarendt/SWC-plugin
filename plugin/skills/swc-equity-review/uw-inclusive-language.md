# UW Inclusive Language Reference for Lesson Review

This file provides practical, text-level guidance derived from the University of
Washington IT Inclusive Language Guide
(https://it.uw.edu/guides/identity-diversity-inclusion/inclusive-language-guide/)
for use by `/swc-equity-review`. It is the source of truth for check L4 and
supplements checks L2 and L3.

---

## Check L4 — Racially-coded and Culturally Appropriative Technical Language (Non-critical)

Software Carpentry lessons frequently teach tools (Git, networking, system
administration) that use terminology with documented racial or cultural harm.
This check scans for those terms in episode prose and instructs learners to use
inclusive alternatives — regardless of whether the terms appear in tool output.

**Note on tool output:** If an episode must reference a term because it appears
in tool output the learner will see (e.g., `git init` once defaulted to `master`),
flag it and suggest the episode add a brief explanatory note rather than deleting
the reference. The instructor should acknowledge the legacy and show the inclusive
alternative.

### Terms to flag and alternatives:

**Version control and branching:**

| Problematic | Preferred alternative | Source |
|-------------|----------------------|--------|
| `master` branch / master branch | `main`, trunk, primary branch | UW IT guide; Git project |
| master/slave relationship | primary/replica, leader/follower, parent/worker | UW IT guide |
| Scrum master | Agile Lead, Scrum Facilitator | UW IT guide |

**Security and access control:**

| Problematic | Preferred alternative | Source |
|-------------|----------------------|--------|
| blacklist | deny list | UW IT guide |
| whitelist | allow list | UW IT guide |
| blackbox / black-box | closed system, opaque system | UW IT guide |
| whitebox / white-box | open system, clear system | UW IT guide |
| blackhat hacker | malicious hacker, unethical hacker | UW IT guide |
| whitehat hacker | ethical hacker, security researcher | UW IT guide |

**Process and organizational terms:**

| Problematic | Preferred alternative | Source |
|-------------|----------------------|--------|
| grandfather clause | legacy status, exempt status | UW IT guide |
| mob programming | collaborative programming, whole-team programming | UW IT guide |
| tribal knowledge | institutional knowledge, organizational knowledge | UW IT guide |
| brown bag (session) | lunch and learn, tech talk | UW IT guide |

**Cultural appropriation in technical roles and metaphors:**

| Problematic | Preferred alternative | Source |
|-------------|----------------------|--------|
| ninja (as in "Python ninja") | expert, specialist | UW IT guide |
| guru | expert, specialist | UW IT guide |
| sherpa | guide, coach, mentor | UW IT guide |
| pow wow | meeting, huddle, standup | UW IT guide |
| spirit animal | role model, inspiration | UW IT guide |
| totem pole (as hierarchy metaphor) | hierarchy, ranking | UW IT guide |
| off the reservation | out of bounds, outside the norm | UW IT guide |
| peanut gallery | audience, cheap seats | UW IT guide |

**Miscellaneous:**

| Problematic | Preferred alternative | Source |
|-------------|----------------------|--------|
| cakewalk | easy, straightforward | UW IT guide |
| gyp / gip | scam, rip off, overcharge | UW IT guide |
| no can do | I can't do that, not feasible | UW IT guide |
| open the kimono | full disclosure, share openly | UW IT guide |
| first-class citizen (computing metaphor) | primary type, supported value | UW IT guide |

**Pass condition:** No episode prose uses any term listed above. Terms that
appear only within quoted tool output or command output blocks are not flagged,
but the episode should include a note acknowledging the legacy term if a learner
is likely to encounter it.

---

## Additional Terms Extending Check L2 (Gendered Defaults)

The following terms supplement `swc-pedagogy.md` Check L2. Add to L2 scans:

| Problematic | Preferred alternative |
|-------------|----------------------|
| freshman / freshmen | first-year student |
| upperclassman | junior/senior student, returning student |
| housekeeping (as structural metaphor in lesson intros) | maintenance, cleanup, overview |
| manning (as a verb: "manning a station") | staffing, working |
| manpower | workforce, human effort, labor |
| ladies / gals (as group address) | folks, people, everyone |
| mankind | humankind, humanity |
| virgin (as in "virgin dataset", "virgin install") | fresh, untouched, initial |
| webmaster | web manager, site owner |

---

## Additional Terms Extending Check L3 (Ableist Language)

The following terms supplement `swc-pedagogy.md` Check L3. Add to L3 scans:

| Problematic | Preferred alternative |
|-------------|----------------------|
| blind to / blind spot | unaware of, imperceptive to, biased toward |
| deaf to | unwilling to listen, ignored |
| cripple / crippling | inhibits, hinders, prevents |
| dumb / dumb-down | simplify, make accessible |
| normal (implying disability is abnormal) | nondisabled, neurotypical |
| see (in instructions: "see the diagram") | read, refer to, visit |
| gray beard (for experienced person) | experienced person, veteran |
