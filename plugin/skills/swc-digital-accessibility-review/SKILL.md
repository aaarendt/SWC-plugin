# Skill: swc-digital-accessibility-review

**Trigger:** `/swc-digital-accessibility-review <path-or-url> [source.md]`

**Arguments:**
- `<path-or-url>` — Required. Local path to a rendered HTML file (e.g.,
  `_build/html/episodes/01-intro.html`) or a URL to a hosted page (e.g.,
  `https://example.org/workshop/01-intro.html`).
- `[source.md]` — Optional. Path to the source `.md` episode file. When provided,
  flagged issues include a "Fix in source:" reference pointing to the relevant line
  or block in the source file.

**Purpose:** Reviews a single rendered HTML page from a Workbench or Jupyter Book
output against WCAG 2.1 Level AA requirements and UW APS 9.0 digital accessibility
policy. Produces a structured report with flagged issues (element reference, severity,
suggested fix), passed checks, and a compliance verdict. Runs at Stage 9 of the SWC
workshop development pipeline — after rendering (Stage 8). Cannot run on Markdown
source; requires a rendered HTML file or hosted URL. Can be re-run on any revised page.

**Position in pipeline:** Stage 9 — after rendering (Stage 8). Requires rendered
HTML output; cannot run on Markdown source.

---

## Section 2 — Guard Checks and Input Collection

Run all three guard checks in order. Halt immediately on the first failure.

### Guard 1 — Argument provided

If no argument is given, halt and print:

```
No file or URL specified.
Usage: /swc-digital-accessibility-review <path-or-url> [source.md]
Example: /swc-digital-accessibility-review _build/html/episodes/01-intro.html
```

### Guard 2 — Target is valid

**If the argument starts with `http://` or `https://`:** accept it as a URL and
proceed (no filesystem check possible).

**If the argument is a local path:**

Check that the file exists. If not found, halt and print:

```
File not found: [path]
Check the path and try again.
```

Check that the file ends in `.html` or `.htm`. If the file exists but has a different
extension, halt and print:

```
Expected an HTML file. Got: [extension]
Provide a path to rendered HTML output, not a source markdown file.
```

### Guard 3 — Reference file present

Check that
`plugin/skills/swc-digital-accessibility-review/wcag-accessibility-criteria.md`
exists relative to the plugin root. If not found, halt and print:

```
Cannot run accessibility review: wcag-accessibility-criteria.md not found.
Check that the SWC plugin is correctly installed.
```

### Source File Resolution

After all guards pass, resolve the optional source `.md` file:

1. **If a second argument was provided:** use it as the source file path. If the file
   does not exist, warn and continue without source references:
   ```
   Source file not found: [path] — fix-in-source references will be omitted.
   ```

2. **If no second argument was given:** look for a `.md` file whose stem matches the
   HTML filename in `episodes/`. Example: `01-intro.html` →
   `episodes/01-intro.md`. If found, use it silently. If not found, proceed
   without source references (not an error; do not print anything).

---

## Section 3 — Analysis

### Step 1 — Attempt axe-cli Scan

Run the following commands to save axe results as JSON. The `--reporter json` flag
does not produce clean JSON output; use `--save` instead:

```bash
# For local files — convert the path to a file:// URL first
axe "file://<absolute-path>" --save /tmp/axe-results.json --no-reporter 2>/dev/null
```

If the argument is already a `http://` or `https://` URL, pass it directly:

```bash
axe "<url>" --save /tmp/axe-results.json --no-reporter 2>/dev/null
```

Then read and parse `/tmp/axe-results.json`. The file contains a JSON array;
the first element is the result object with keys `violations`, `passes`,
`incomplete`, and `inapplicable`.

**If the save succeeds and `/tmp/axe-results.json` is valid JSON:** parse the
`violations` array. Each violation has `id` (rule name), `impact`, `nodes`
(affected elements), and `description`. Store as axe findings for use in the
checks below.

**If the command fails** (axe not installed, Chrome not found, network error,
non-zero exit, or `/tmp/axe-results.json` is missing or not valid JSON): set
axe findings to empty and note degraded mode.
The degraded-mode message to include in the report header is:

```
axe-cli not available — color contrast (A3) and keyboard navigation (A7) were not
automatically checked. To enable these checks, add Node.js to your workshop
environment via pixi.toml:

  # In pixi.toml, add under [dependencies]:
  nodejs = "*"

  # Then run:
  pixi run npm install -g axe-cli

Re-run /swc-digital-accessibility-review after installing.
```

### Step 2 — Read HTML Content

**If the argument is a local file:** read the full file content. Do not truncate.

**If the argument is a URL:** Claude cannot fetch live URLs directly.
- If the axe scan in Step 1 succeeded, proceed using axe findings for all checks.
  Claude-only checks (A1 semantic adequacy, A2 heading text, A4 link text, A5 widget
  labels, A7 static attributes) will be noted as "not performed — URL input without
  local HTML" in the report.
- If the axe scan also failed, halt and print:
  ```
  Cannot analyse a URL without axe-cli installed.
  To install via pixi: add nodejs = "*" to pixi.toml [dependencies], then run:
    pixi run npm install -g axe-cli
  Alternatively, provide a local HTML file path.
  ```

### Step 3 — Read Reference File

Read `plugin/skills/swc-digital-accessibility-review/wcag-accessibility-criteria.md`
in full before running any checks. This file defines pass conditions, failure patterns,
severity levels, and numerical thresholds for each check.

### Step 4 — Run Checks A1–A7

Collect all flags before writing the report — do not halt on a failing check.
Each check produces either a pass (no flag) or one or more flags.

Scope all heading checks (A2) and content checks (A1, A4, A5) to the main content
area (`<main>` or `<article>` if present). Fall back to the full document if neither
element is found.

---

### GROUP A — Accessibility

#### A1 — Alternative Text
**Primary analyzer:** Claude + axe  
**WCAG:** 1.1.1 Non-text Content (Level A)

Scan all `<img>` elements in the main content area. For each:

- **Missing `alt` attribute:** flag as **critical**
- **`alt=""` on an image that appears informational** (inside `<figure>`, has a
  `<figcaption>`, or is in a teaching/exercise content section): flag as **critical**
- **`alt` text that is a filename, or is only "image", "figure", "figure N", "output",
  "chart", or begins with "image of" / "picture of":** flag as **moderate**

Also merge any axe findings for rules `image-alt` and `image-redundant-alt`.

For each flag, apply context: if an image is clearly decorative (inside `<nav>`,
`<footer>`, or has a class suggesting a layout role), downgrade critical to moderate.

**Flag template:**

```
[A1] Alt text — [critical|moderate]:
  Element: <img src="[src]">
  Found: [missing alt attribute | empty alt on informational image | inadequate alt text: "[text]"]
  WCAG: 1.1.1 Non-text Content (Level A)
  Fix: [Add alt="[description of figure content]" | Replace alt text with a description
       that conveys the content and function of the image]
  [Fix in source: [file]:[line] — update the image directive's :alt: option]
```

---

#### A2 — Heading Hierarchy
**Primary analyzer:** Claude (+ axe for `heading-order` rule)  
**WCAG:** 1.3.1 Info and Relationships (Level A)

Extract all heading elements (`<h1>`–`<h6>`) in document order within the scoped
content area. Check:

- **More than one `<h1>`:** flag each extra `<h1>` beyond the first as **moderate**
- **Heading level skip** (any case where level N is followed by a heading at level
  N+2 or deeper without an intervening level N+1): flag as **moderate**
- **Non-descriptive heading text** — any heading whose full text is one of: "Section",
  "Note", "Example", "Introduction", "Summary", "Overview", or a single generic word:
  flag as **minor**

Merge axe `heading-order` findings.

**Flag template:**

```
[A2] Heading hierarchy — [moderate|minor]:
  Element: <[hN]>[text]</[hN]>
  Found: [multiple h1 elements | heading level skipped from h[N] to h[M] | non-descriptive heading text]
  WCAG: 1.3.1 Info and Relationships (Level A)
  Fix: [Use only one h1 per page | Add the missing h[N-level] heading | Replace with a descriptive heading]
  [Fix in source: [file]:[line]]
```

---

#### A3 — Color Contrast
**Primary analyzer:** axe  
**WCAG:** 1.4.3 Contrast Minimum (Level AA)

**If axe findings are available:**

Map axe `color-contrast` violations to flags:
- Normal text with contrast ratio below 4.5:1: **moderate**
- Large text (≥ 18pt or ≥ 14pt bold) with contrast ratio below 3:1: **moderate**
- UI component below 3:1: **minor**

**If axe is not available:** produce one informational note (not counted as a flag):

```
[A3] Color contrast — not checked:
  axe-cli was not available. To enable this check, add Node.js to your workshop
  environment via pixi.toml (add nodejs = "*" under [dependencies], then run
  pixi run npm install -g axe-cli) and re-run to verify WCAG 1.4.3 contrast
  requirements (4.5:1 normal text, 3:1 large text).
```

**Flag template (when axe available):**

```
[A3] Color contrast — [moderate|minor]:
  Element: [CSS selector from axe finding]
  Found: contrast ratio [N:1] (required: [4.5:1 | 3:1] for [normal | large] text)
  WCAG: 1.4.3 Contrast Minimum (Level AA)
  Fix: Adjust foreground or background color to meet the required ratio.
       Use the WebAIM Contrast Checker to verify: https://webaim.org/resources/contrastchecker/
```

---

#### A4 — Descriptive Link Text
**Primary analyzer:** Claude (+ axe for `link-name`)  
**WCAG:** 2.4.4 Link Purpose in Context (Level AA)

Scan all `<a>` elements. For each, evaluate the visible anchor text (text content,
excluding nested `<img>` alt text which is handled by A1):

- **Anchor text is empty with no `aria-label`:** flag as **critical** (also caught by
  axe `link-name`; do not double-count if axe already flagged it)
- **Anchor text exactly matches (case-insensitive):** "click here", "here", "read more",
  "more", "link", "this", "see more": flag as **moderate**
- **Anchor text is a bare URL** (visible text starts with `http://` or `https://`):
  flag as **moderate**
- **Multiple links with identical text but different `href` values:** flag the set as
  **moderate** (one flag for the group, not one per link)

Merge axe `link-name` and `duplicate-link-name` findings.

**Flag template:**

```
[A4] Non-descriptive link text — [critical|moderate]:
  Element: <a href="[href]">[text]</a>
  Found: [empty link with no aria-label | link text pattern matched: "[text]" | duplicate link text with different destinations]
  WCAG: 2.4.4 Link Purpose (Level AA)
  Fix: Replace link text with a description of the destination or action
       (e.g., "Download episode data as CSV" instead of "click here")
  [Fix in source: [file]:[line]]
```

---

#### A5 — Code Block Accessibility
**Primary analyzer:** Claude  
**WCAG:** 1.3.1 Info and Relationships (Level A); 4.1.2 Name, Role, Value (Level A)

Scan all `<pre>`, `<code>`, and elements with a class containing "highlight" or
"source". Also scan for `<svg>` and `<img>` elements that may contain code.

- **`<svg>` element that renders code** (detected by class names like "highlight",
  "source", or child `<text>` elements containing code-like content) **without a
  `<title>` or `aria-label`:** flag as **critical**
- **`<img>` element rendering code** (src contains "highlight" or the image is inside
  a code cell output): covered by A1; skip here to avoid duplication
- **Interactive Jupyter widget** (`<div class="widget-*">` or `<div class="jp-*">`)
  **without `aria-label` or `aria-labelledby`:** flag as **moderate**
- **`<pre>` or `<code>` block with `aria-hidden="true"`** where it is the only
  representation of that code: flag as **moderate**

Standard `<pre><code class="language-*">` blocks pass without additional attributes.

**Flag template:**

```
[A5] Code block accessibility — [critical|moderate]:
  Element: [element selector]
  Found: [code rendered as SVG without text alternative | interactive widget missing aria-label | code block aria-hidden]
  WCAG: 1.3.1 Info and Relationships (Level A) / 4.1.2 Name, Role, Value (Level A)
  Fix: [Replace SVG code rendering with <pre><code> | Add aria-label="[description of widget]" | Remove aria-hidden from code block]
```

---

#### A6 — Video and Audio Captions / Transcripts
**Primary analyzer:** Claude + axe  
**WCAG:** 1.2.2 Captions Prerecorded (Level AA); 1.2.3 Audio Description or Media Alternative (Level A); 1.2.1 Audio-only Prerecorded (Level A)

Scan for `<video>` and `<audio>` elements.

**If no `<video>` or `<audio>` elements are found:** check A6 passes automatically.
Record as "A6 Video/audio captions — not applicable (no media elements found)" in
the Passed Checks section.

**For each `<video>` element without a `muted` attribute:**

- No `<track kind="captions">` child: flag as **critical**
- `<track kind="captions">` present but `src` attribute is empty or missing:
  flag as **moderate**

**For each `<audio>` element:**

- No transcript link (an `<a>` element) within 500 characters of the `<audio>` element
  in document order: flag as **critical**

Merge axe `video-caption` findings.

**Flag template:**

```
[A6] Missing captions/transcript — [critical|moderate]:
  Element: <[video|audio] src="[src]">
  Found: [no captions track | empty or missing track src | no transcript link within 500 chars]
  WCAG: [1.2.2 Captions Prerecorded Level AA | 1.2.3 Audio Description Level A | 1.2.1 Audio-only Level A]
  Fix: [Add <track kind="captions" src="captions.vtt" srclang="en"> inside the <video> element |
        Add a non-empty src to the existing <track> | Add a link to a text transcript after the <audio> element]
  [Fix in source: [file]:[line]]
```

---

#### A7 — Keyboard Navigability
**Primary analyzer:** axe (+ Claude for static attribute checks)  
**WCAG:** 2.1.1 Keyboard (Level A)

**Claude static checks (run regardless of axe availability):**

- `<div>` or `<span>` with an `onclick` attribute and no `role` attribute:
  flag as **moderate**
- Any interactive element (`<a>`, `<button>`, or element with `role="button"`) with
  `tabindex="-1"` and no `id` that appears as an `aria-controls` or `aria-activedescendant`
  target (indicating programmatic focus management): flag as **moderate**

**If axe findings are available:** merge violations for rules `keyboard`,
`focus-trap`, and `scrollable-region-focusable` as **moderate** flags.

**If axe is not available:** append to the report's Passed Checks section:
"A7 Keyboard navigation — partially checked (static attribute checks only; install
axe-cli for full keyboard coverage)."

**Flag template:**

```
[A7] Keyboard navigation — moderate:
  Element: [element selector]
  Found: [div/span with onclick but no role | tabindex="-1" on interactive element without focus management | axe: [rule name]]
  WCAG: 2.1.1 Keyboard (Level A)
  Fix: [Add role="button" and a keydown/keyup handler | Remove tabindex="-1" or add programmatic focus management | [axe-suggested fix]]
```

---

## Section 4 — Confirmation, Verdict, and Output File

### Confirmation Prompt

After running all checks and before writing any file, print:

```
Accessibility review complete. Ready to write:
  Output: accessibility-review.md
  Target: [path-or-url]
  Flags found: [total] ([critical] critical, [moderate] moderate, [minor] minor)
  axe-cli: [used | not available — degraded mode]

Proceed? (yes/no)
```

If the user replies **no**, print `Accessibility review cancelled. No files written.`
and halt. Do not write any files.

### Verdict Rules

Apply in order. The first matching rule determines the verdict.

```
NON-COMPLIANT
  — if any critical flag is present

NEEDS REMEDIATION
  — if no critical flags are present, but one or more moderate or minor flags are present

COMPLIANT
  — if no flags of any severity were produced
```

The A3 informational note (when axe is unavailable) is not counted as a flag and does
not affect the verdict.

### Output File

**Path:** `accessibility-review.md` in the project root. Overwrite completely on rerun;
never append.

**Write the report using this template:**

```markdown
# Digital Accessibility Review

**Target:** [path-or-url]
**Reviewed:** [YYYY-MM-DD]
**Standard:** WCAG 2.1 Level AA / UW APS 9.0
**axe-cli:** [version string from axe output, or "not available — degraded mode"]
**Verdict:** [COMPLIANT | NEEDS REMEDIATION | NON-COMPLIANT]

[If source file was used, add:]
**Source file:** [path]

[If axe not available, add:]
**Note:** axe-cli was not available. Checks A3 (color contrast) and A7 (keyboard
navigation) were not fully automated; manual verification is required for these checks.
To enable full automated checking, add nodejs = "*" to pixi.toml [dependencies] and
run pixi run npm install -g axe-cli.

---

## Flagged Issues

[If no flags were produced, write exactly:]
None — all checks passed.

[For each flag, in check order A1 → A2 → A3 → A4 → A5 → A6 → A7:]

### [Flag code] — [brief label, e.g. "Missing alt text on figure"]

**Severity:** [Critical | Moderate | Minor]
**Detail:**
[full flag text as specified in Section 3]

[Repeat for each flag]

---

## Passed Checks

[Bullet list of every check that produced no flags:]
- [Code] [Check name]

[Skipped or partially checked:]
- [Code] [Check name] — not applicable ([reason, e.g., "no video/audio elements found"])
- [Code] [Check name] — not automated ([reason, e.g., "axe-cli not available"])
- [Code] [Check name] — partially checked ([reason, e.g., "static attributes only; install axe-cli for full coverage"])

---

## Verdict: [COMPLIANT | NEEDS REMEDIATION | NON-COMPLIANT]

[COMPLIANT:] All checks passed. This page meets WCAG 2.1 Level AA requirements.
[NEEDS REMEDIATION:] [N] issue(s) flagged. Address before publishing.
[NON-COMPLIANT:] [N] critical issue(s) flagged. This page does not meet UW APS 9.0
requirements and must be remediated before publication.

---

*Generated by /swc-digital-accessibility-review — Stage 9 of the SWC workshop development pipeline.*
*Re-run after remediation to update this report.*
```

### Conversation Summary

After writing the report, print:

```
Accessibility review complete: [COMPLIANT | NEEDS REMEDIATION | NON-COMPLIANT]

  Target:          [path-or-url]
  Report:          accessibility-review.md

  Critical flags:  [N]
  Moderate flags:  [N]
  Minor flags:     [N]
  Checks passed:   [N of applicable checks]
  axe-cli:         [used | not available]
```

If the verdict is COMPLIANT, append:

```
This page meets WCAG 2.1 AA requirements. All pipeline stages complete.
```

If the verdict is NEEDS REMEDIATION or NON-COMPLIANT, append:

```
See accessibility-review.md for details.
Re-run /swc-digital-accessibility-review after making fixes.
```

---

## Section 5 — Constraints and Edge Cases

- **No argument given:** Halt with Guard 1 message. Do not write any files.

- **Local file not found:** Halt with Guard 2 "File not found" message. Do not write
  any files.

- **File is not `.html` or `.htm`:** Halt with Guard 2 "Expected an HTML file" message.
  Do not write any files.

- **URL given but axe not available:** Halt with the pixi-aware install message. Do not
  write any files.

- **Reference file missing:** Halt with Guard 3 message. Do not write any files.

- **axe-cli exits non-zero but IS installed** (e.g., a page load error or unsupported
  flag): Treat as degraded mode. Record the axe error message in the report header
  under a "axe error:" line. Proceed with Claude-only checks.

- **axe produces 0 violations:** Treat as a clean axe result. Proceed with Claude HTML
  checks; verdict may still flag issues Claude finds independently.

- **No `<video>` or `<audio>` elements:** Check A6 passes automatically. Record as
  "A6 Video/audio captions — not applicable (no media elements found)" in Passed Checks.

- **Source `.md` file specified but not found:** Warn in the conversation
  (`Source file not found: [path] — fix-in-source references will be omitted`) and
  continue without source references. Do not halt.

- **Source file not specified and no matching file found in `episodes/`:**
  Proceed without source references. Do not print anything. Not an error.

- **User answers "no" to confirmation prompt:** Print
  `Accessibility review cancelled. No files written.` and halt. Do not write any files.

- **`accessibility-review.md` already exists (rerun):** Overwrite it completely. Never
  append. The report always reflects the current state of the page at the time of the
  most recent invocation.

- **HTML file is very large (> 1 MB):** Read and check; do not truncate. If Claude
  context limits prevent scanning all sections, note in the report which sections were
  not fully covered (e.g., "A1 check: first 500 images scanned; file truncated").

- **Multiple images with the same `src`:** Produce one flag per distinct `src`, not one
  flag per occurrence.

- **axe returns a violation already caught by Claude:** Merge into the same flag entry
  rather than producing a duplicate. The flag text may note "also detected by axe".
