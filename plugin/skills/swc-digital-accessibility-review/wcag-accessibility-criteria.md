# WCAG Accessibility Criteria Reference

This file provides the enumerable criteria used by `/swc-digital-accessibility-review`
to evaluate rendered HTML against WCAG 2.1 Level AA and UW APS 9.0 requirements.
One section per check (A1–A7). Each section lists: the WCAG success criterion, the
pass condition, failure patterns with severities, and any numerical thresholds.

---

## A1 — Alternative Text

**WCAG success criterion:** 1.1.1 Non-text Content (Level A)

**Rule:** Every `<img>` element that conveys information must have a non-empty `alt`
attribute that describes the content and function of the image. Decorative images
(spacers, purely ornamental borders) must have `alt=""` to be skipped by screen readers.

**Pass condition:** All informational images have a non-empty `alt` attribute whose
text meaningfully describes the content of the image. All decorative images have
`alt=""`.

**Failure patterns:**

| Pattern | Severity |
|---|---|
| `<img>` with no `alt` attribute at all | Critical |
| `<img alt="">` that appears informational (inside `<figure>`, has a `<figcaption>`, or sits in a content section) | Critical |
| `alt` text that is a filename (e.g., `fig-01.png`, `output_0.png`) | Moderate |
| `alt` text that is only "image", "photo", "figure", "figure N", "output", or "chart" without further description | Moderate |
| `alt` text that begins with "image of" or "picture of" (redundant with `<img>` role) | Minor |

**Jupyter Book / code output note:** Jupyter cell outputs rendered as PNG images
(e.g., matplotlib figures) are informational. Their `alt` text must describe the
figure content (axes, trend, key values), not merely say "output" or leave it empty.

---

## A2 — Heading Hierarchy

**WCAG success criterion:** 1.3.1 Info and Relationships (Level A)

**Rule:** Heading levels must form a logical, non-skipping hierarchy. The page should
have exactly one `<h1>`. Heading text must be descriptive enough to convey the section
topic out of context (e.g., in a table of contents).

**Scope:** Apply heading checks to the main content area (`<main>` or `<article>` if
present). Navigation landmarks (`<nav>`, `<header>`, `<footer>`) may have their own
heading structures and are excluded.

**Pass condition:** Exactly one `<h1>` in the main content area; no heading level is
skipped; all heading text is descriptive.

**Failure patterns:**

| Pattern | Severity |
|---|---|
| More than one `<h1>` in the main content area | Moderate |
| A heading level is skipped (e.g., `<h2>` is immediately followed by `<h4>`) | Moderate |
| Heading text is a single generic word: "Section", "Note", "Example", "Introduction", "Summary", "Overview" | Minor |

**Jupyter Book note:** Episode titles render as `<h1>`. Teaching section headings
(`## Teaching Content`, `## Exercises`) render as `<h2>`. Subsections within those
render as `<h3>`. This hierarchy is correct; flag only deviations from it.

---

## A3 — Color Contrast

**WCAG success criterion:** 1.4.3 Contrast (Minimum) (Level AA)

**Rule:** Text must have sufficient contrast against its background so that people
with low vision can read it.

**Numerical thresholds:**

| Text type | Minimum contrast ratio |
|---|---|
| Normal text (< 18pt regular or < 14pt bold) | 4.5:1 |
| Large text (≥ 18pt regular or ≥ 14pt bold) | 3:1 |
| UI components and graphical objects (borders, icons that convey meaning) | 3:1 |
| Decorative text, text in inactive UI components, logotype text | Exempt |

**Pass condition:** All text meets the required contrast ratio for its size and weight
against its computed background color.

**Failure patterns:**

| Pattern | Severity |
|---|---|
| Normal text with contrast ratio below 4.5:1 | Moderate |
| Large text with contrast ratio below 3:1 | Moderate |
| UI component borders or icons below 3:1 when they convey meaning | Minor |

**Analysis note:** Color contrast requires computed CSS values (foreground and background
colors resolved from linked stylesheets). This check is performed by axe-cli, which
evaluates the rendered DOM. Claude cannot reliably compute contrast from static HTML
alone. If axe-cli is not available, this check is recorded as unverified in the report.

**Code block note:** Monospace text in Jupyter Book syntax-highlighted code blocks
must meet the 4.5:1 threshold. Highlighted tokens (strings, keywords, comments) are
each evaluated against the code block background color.

---

## A4 — Descriptive Link Text

**WCAG success criterion:** 2.4.4 Link Purpose in Context (Level AA)

**Rule:** The text content of every hyperlink must identify its destination or purpose
without requiring the reader to look at surrounding context. A screen reader user
navigating by links alone must understand where each link leads.

**Pass condition:** All `<a>` element text content identifies the destination or action.
Context-dependent links are acceptable only if the surrounding sentence makes the
purpose clear (WCAG allows context; flag only cases where no context helps).

**Failure patterns:**

| Pattern | Severity |
|---|---|
| Anchor text is exactly (case-insensitive): "click here", "here", "read more", "more", "link", "this", "see more" | Moderate |
| Anchor text is a bare URL displayed as visible text (e.g., `https://example.com/very-long-path`) | Moderate |
| Multiple links on the page with identical text but different `href` values | Moderate |
| Anchor text is empty (no visible text and no `aria-label`) — note: also caught by axe `link-name` rule | Critical |

**Pass examples:** "Download the episode data as CSV", "WCAG 2.1 success criterion 1.1.1",
"SWC Instructor Guide", "View the rendered Jupyter Book site"

---

## A5 — Code Block Accessibility

**WCAG success criteria:** 1.3.1 Info and Relationships (Level A); 4.1.2 Name, Role,
Value (Level A)

**Rule:** All code content must be accessible to screen readers. The standard accessible
pattern for code in HTML is `<pre><code>` with optional syntax highlighting via
`class="language-*"` on the `<code>` element.

**Pass condition:** All code is presented in `<pre><code>` or has a text equivalent
accessible to screen readers. Interactive code widgets have accessible names.

**Failure patterns:**

| Pattern | Severity |
|---|---|
| Code rendered as an `<svg>` element without a text equivalent (`<title>` or `aria-label`) | Critical |
| Code rendered as an `<img>` element without descriptive `alt` text (also flagged by A1) | Critical |
| Interactive Jupyter widget (`<div class="widget-*">`, `<div class="jp-*">`) with no `aria-label` or `aria-labelledby` | Moderate |
| `<pre>` or `<code>` block with `aria-hidden="true"` that is the only representation of that code | Moderate |

**Pass note:** A `<code class="language-python">` block inside `<pre>` is fully
accessible. Syntax-highlight spans inside it (e.g., `<span class="k">`) do not
require individual labels.

---

## A6 — Video and Audio Captions / Transcripts

**WCAG success criteria:**
- 1.2.2 Captions (Prerecorded) — Level AA: synchronized captions for all prerecorded
  video with audio
- 1.2.3 Audio Description or Media Alternative (Prerecorded) — Level A: audio description
  or text alternative for prerecorded video
- 1.2.1 Audio-only and Video-only (Prerecorded) — Level A: text transcript for audio-only

**Rule:** Any `<video>` element that includes an audio track must have synchronized
captions. Any `<audio>` element must have a linked text transcript. Auto-generated
captions (e.g., YouTube auto-captions without review) do not satisfy this requirement.

**Pass condition (automatic):** If no `<video>` or `<audio>` elements are present on
the page, check A6 passes automatically and is recorded as "not applicable".

**Failure patterns:**

| Pattern | Severity |
|---|---|
| `<video>` (without `muted` attribute) with no `<track kind="captions">` child element | Critical |
| `<video>` with a `<track kind="captions">` whose `src` attribute is empty or missing | Moderate |
| `<audio>` element with no transcript link within 500 characters in DOM order | Critical |
| `<video>` or `<audio>` loaded via JavaScript with no static `<track>` or transcript anchor | Moderate |

**Captions file note:** A valid captions track references a WebVTT (`.vtt`) file via
`<track kind="captions" src="captions.vtt" srclang="en">`. The file must exist at the
referenced path; an empty or broken `src` is flagged as moderate rather than critical
because the intent is present but the implementation is incomplete.

---

## A7 — Keyboard Navigability

**WCAG success criterion:** 2.1.1 Keyboard (Level A)

**Rule:** All interactive functionality must be operable via keyboard alone, without
requiring specific timing for keystrokes. Users must be able to reach every interactive
element using Tab (or arrow keys for widget groups) and activate it with Enter or Space.

**Pass condition:** All links, buttons, form inputs, expandable sections, tabs, and
custom widgets are reachable by Tab key and operable without a mouse.

**Failure patterns (static HTML checks — applied by Claude regardless of axe availability):**

| Pattern | Severity |
|---|---|
| `<div>` or `<span>` with an `onclick` attribute but no `role` attribute | Moderate |
| Interactive element (`<a>`, `<button>`, custom widget) with `tabindex="-1"` and no programmatic focus management evident from surrounding markup | Moderate |

**Failure patterns (axe-detected — only when axe-cli is available):**

| axe rule | Severity |
|---|---|
| `keyboard` — element not reachable by keyboard | Moderate |
| `focus-trap` — keyboard focus is trapped inside a component | Moderate |
| `scrollable-region-focusable` — scrollable region is not keyboard accessible | Moderate |

**Degraded mode note:** When axe-cli is not available, only the static attribute
checks above are performed. Full keyboard navigation testing requires either axe-cli
or manual testing with a physical keyboard.

**Jupyter Book note:** The standard Jupyter Book theme uses accessible navigation
patterns for its sidebar and table of contents. Flag deviations from standard markup
patterns (e.g., custom interactive extensions) rather than the base theme elements.
