# Carpentries Pedagogy Reference for Equity Review

This file encodes practical, text-level guidance derived from the Carpentries
Toolkit of Ideas for use by `/swc-equity-review`. It is the source of truth for
checks L2, L3, I1, I2, T1, and T2. Additional terms for L2 and L3 are defined
in `uw-inclusive-language.md` — apply both files when running those checks.

---

## Check L2 — Gendered Defaults (Non-critical)

Scan episode prose (not code blocks) for language that defaults to male as the
generic or unmarked form.

**Terms and patterns to flag:**

| Pattern | Example | Better alternative |
|---------|---------|-------------------|
| Singular generic "he/him/his" | "When a learner finishes, he should…" | "they/them/their" or restructure |
| Gendered job titles — male form | "chairman", "spokesman", "fireman", "policeman", "stewardess", "mankind" | "chair", "spokesperson", "firefighter", "police officer", "flight attendant", "humanity" |
| Asymmetric gendered marking | "female engineer", "woman scientist" (when male counterpart is unmarked) | "engineer", "scientist" |
| "Guys" as a group address | "Hey guys, let's try this…" | "folks", "everyone", "all", "team" |
| "Man-hours" or "man-made" | "This took 40 man-hours" | "person-hours", "staff-hours", "synthetic", "artificial" |

**Pass condition:** No episode prose uses singular "he/him/his" generically,
no gendered job titles, and group address terms are gender-neutral.

---

## Check L3 — Ableist Language (Non-critical)

Scan episode prose for terms that use disability or neurodivergence as a negative
metaphor or pejorative. Code comments within code blocks are included in this scan.

**Terms to flag:**

```
crazy, insane, nuts, lunatic, psycho, schizo, manic
lame, crippled, crippling
dumb, idiotic, moronic
blind to, turn a blind eye, falls on deaf ears, tone-deaf
sanity check, sanity test
OCD about, OCD-level, bipolar (used non-clinically)
hysterical, hysteria
```

**Pass condition:** None of the listed terms appear in episode prose or code comments.

---

## Check I1 — Idiomatic Expressions (Non-critical)

Scan episode prose for English idioms and colloquialisms that are opaque to
non-native English speakers or learners outside English-dominant countries.

**Expressions to flag:**

```
ballpark figure, ballpark estimate
hit the ground running
bite the bullet
under the hood
boil the ocean
move the needle
low-hanging fruit
drink the Kool-Aid
circle back, loop back
touch base
bandwidth (used metaphorically for capacity)
bandwidth (personal bandwidth, "do you have bandwidth for")
on the same page
put on your radar
move the goalposts
the elephant in the room
red herring
level playing field
burning the midnight oil
```

**Pass condition:** No flagged idiomatic expressions appear in prose. Technical
jargon with precise definitions (e.g., "pipeline", "branch") is not flagged.

---

## Check I2 — Culturally Specific References (Non-critical)

Scan episode prose for references to sports, entertainment, food, or cultural events
that are narrowly regional and would be unfamiliar to international audiences without
explanation.

**Patterns to flag:**

| Category | Examples to flag |
|----------|-----------------|
| US sports | NFL, NBA, MLB, March Madness, Super Bowl, "home run", "touchdown", "batting average" |
| UK sports/culture | Premier League, "cricket analogy", "sticky wicket" |
| US cultural events | Thanksgiving, Fourth of July as assumed shared context |
| Specific TV/film references | Show titles used as assumed-shared shorthand without explanation |
| Food references used as examples | Items specific to one region without acknowledgment |
| Political figures | Named politicians used as illustrative examples without context |

**Pass condition:** Any cultural reference either (a) is internationally recognized
(e.g., "the Olympics"), or (b) is explicitly framed as a regional example so
learners understand it is illustrative.

---

## Check T1 — Gatekeeping Language (Non-critical)

Scan episode prose for words and phrases that imply the content should be obvious,
that struggling is abnormal, or that some learners do not belong.

**Terms and phrases to flag:**

```
obviously
clearly
simply, it's simple, the simple answer
just (as a minimizer: "just run", "just add", "just change")
of course
trivially, trivial
easy, it's easy, this is easy
any programmer knows
real developers, real engineers, real scientists
everyone knows
as you know
you already know
anyone can
```

**Pass condition:** None of the listed minimizing terms appear in episode prose.
Note: "just" as a time word ("I just did X") or adverb of recentness is not flagged —
only flag "just" that minimizes complexity (e.g., "just run the command").

---

## Check T2 — Deficit Framing (Non-critical)

Scan episode prose for phrasing that positions learners as lacking rather than as
developing new skills.

**Patterns to flag:**

| Pattern | Example | Better alternative |
|---------|---------|-------------------|
| Even-beginners framing | "Even a beginner can do this" | "After this episode, you will be able to…" |
| Assumed prior failure | "You've probably struggled with…", "If you've ever been confused by…" | "This topic trips up many learners — we'll clarify it here" |
| Condescending reassurance | "Don't worry, it's not that hard" | Remove or reframe as a learning outcome |
| Implied low bar | "You probably don't know X, but…" | "X is introduced here" |
| Struggle-as-default framing | "Most people find this really difficult" | "This takes practice; exercises will build your confidence" |

**Pass condition:** No episode prose uses deficit-framing patterns listed above.
