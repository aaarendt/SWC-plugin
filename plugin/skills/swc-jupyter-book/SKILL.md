# Skill: swc-jupyter-book

**Trigger:** This skill runs when the user invokes `/swc-jupyter-book`.

**Purpose:** Renders the final lesson site in one command by detecting the configured
build format (Jupyter Book 2.0 or Workbench), verifying required tools are installed,
and running the appropriate build command. This is Stage 9 of the workshop development
pipeline — the final step after all episode content has been written and reviewed.

**Guard check:** On invocation, check for `myst.yml` AND `config.yaml` in the project root.

- If **both** found: halt and print:
  ```
  Both myst.yml and config.yaml found in project root.
  This project appears to be configured for multiple formats.
  Please remove one config file and re-invoke /swc-jupyter-book.
  ```

- If **neither** found: halt and print:
  ```
  No build config found (myst.yml or config.yaml).
  Please run /swc-repo-scaffold first to generate the lesson repository structure.
  ```

- If **exactly one** found: proceed.

Do not write any files. Do not proceed if the guard check fails.

---

## Section 2 — Parameter Collection and Confirmation

No parameters to collect — the build format is auto-detected from the config file.

Before building, gather information and display a confirmation prompt:

1. **Detect format:**
   - If `myst.yml` exists: format is `Jupyter Book 2.0`
   - If `config.yaml` exists: format is `Workbench`

2. **For Jupyter Book 2.0 only — detect environment:**
   - Check if `pixi.toml` exists in the project root
   - If present: environment is `pixi`
   - If absent: environment is `system myst`

3. **Count episodes:**
   - Count `.md` files in `episodes/` directory
   - If `episodes/` does not exist, set count to `0`

4. **Display confirmation prompt:**

   **For Jupyter Book 2.0:**
   ```
   Ready to render lesson site.

   Format:      Jupyter Book 2.0
   Config:      myst.yml
   Environment: [pixi | system myst]
   Episodes:    [N] files in episodes/

   Proceed with build? (yes / no)
   ```

   **For Workbench:**
   ```
   Ready to render lesson site.

   Format:   Workbench
   Config:   config.yaml
   Episodes: [N] files in episodes/

   Proceed with build? (yes / no)
   ```

5. **Wait for confirmation:**
   - If user types `no`: halt and print `Build cancelled.`
   - If user types `yes`: proceed to Section 3

---

## Section 3 — Workflow Steps

### Step 1: Verify Build Tool is Installed

**For Jupyter Book 2.0 with `pixi.toml` present:**
- Run `pixi --version`
- If command fails or returns non-zero: halt and print the message from Section 4 ("pixi not installed")

**For Jupyter Book 2.0 without `pixi.toml`:**
- Run `myst --version`
- If command fails or returns non-zero: halt and print the message from Section 4 ("myst not installed")

**For Workbench:**
- Run `Rscript -e 'packageVersion("sandpaper")'`
- If command fails or returns non-zero: halt and print the message from Section 4 ("R/sandpaper not installed")

### Step 2: Run Build Command

**For Jupyter Book 2.0 with `pixi.toml` present:**
1. Run `pixi install` in the project root
   - Display output to user
   - If this fails, proceed to Step 3 (failure handling)
2. Run `pixi run build` in the project root
   - Display output to user
   - Proceed to Step 3

**For Jupyter Book 2.0 without `pixi.toml`:**
- Run `myst build --html` in the project root
- Display output to user
- Proceed to Step 3

**For Workbench:**
- Run `Rscript -e 'sandpaper::build_lesson()'` in the project root
- Display output to user
- Proceed to Step 3

### Step 3: Handle Build Result

Check the exit status of the build command.

**If exit status is 0 (success):**
- Print the success message from Section 4 corresponding to the format and environment

**If exit status is non-zero (failure):**
- Display the raw stderr and stdout from the build command
- Print a blank line
- Print the build failure message from Section 4 corresponding to the format and environment
- Do not attempt to fix automatically; halt after displaying suggestions

---

## Section 4 — Output Specifications

This skill writes no files. All outputs are console messages.

### Build Tool Not Installed — pixi (Jupyter Book 2.0 with pixi.toml)

```
pixi is not installed but pixi.toml was found.

To install pixi:
  curl -fsSL https://pixi.sh/install.sh | bash

After installation, restart your shell and re-invoke /swc-jupyter-book.
See https://pixi.sh for full installation docs.
```

### Build Tool Not Installed — myst (Jupyter Book 2.0 without pixi.toml)

```
myst CLI is not installed.

To install myst:
  npm install -g mystmd

After installation, re-invoke /swc-jupyter-book.
See https://mystmd.org for full installation docs.
```

### Build Tool Not Installed — R/sandpaper (Workbench)

```
R or the sandpaper package is not installed.

To install sandpaper:
  R -e 'install.packages("sandpaper", repos = "https://carpentries.r-universe.dev")'

See https://carpentries.github.io/sandpaper-docs/ for full installation docs.
```

### Success Message — Jupyter Book 2.0 with pixi

```
✓ Lesson site built successfully.

Format:      Jupyter Book 2.0
Environment: pixi
Output:      _build/html/

To preview the site, start the local server:
  pixi run preview

The site will be available at http://localhost:3000
(Note: Opening _build/html/index.html directly in a browser will not work correctly)
```

### Success Message — Jupyter Book 2.0 without pixi

```
✓ Lesson site built successfully.

Format:      Jupyter Book 2.0
Environment: system myst
Output:      _build/html/

To preview the site, start the local server:
  myst start

The site will be available at http://localhost:3000
(Note: Opening _build/html/index.html directly in a browser will not work correctly)
```

### Success Message — Workbench

```
✓ Lesson site built successfully.

Format: Workbench
Output: site/

To preview locally, run:
  Rscript -e 'sandpaper::serve()'
```

### Build Failure Message — Jupyter Book 2.0 with pixi

After displaying raw build output, print:

```
Build failed. Common fixes:

- If the error mentions a missing Python package (ModuleNotFoundError or ImportError):
  Add the package to your environment: pixi add <package-name>
  Example: pixi add numpy pandas matplotlib

- If the error mentions YAML syntax:
  Check myst.yml for syntax errors (missing colons, incorrect indentation)

- If the error mentions MyST directives or fenced divs:
  Check episode files in episodes/ for malformed fenced divs (:::, ::::, etc.)
  Ensure all opening fences have matching closing fences

- If the error mentions "task not found" or "build task":
  Check pixi.toml [tasks] section — the build task should be defined:
  build = "myst build --html"

- If episodes/ is empty or missing:
  Episode content has not been written yet. Write episode content before building.
```

### Build Failure Message — Jupyter Book 2.0 without pixi

After displaying raw build output, print:

```
Build failed. Common fixes:

- If the error mentions YAML syntax:
  Check myst.yml for syntax errors (missing colons, incorrect indentation)

- If the error mentions MyST directives or fenced divs:
  Check episode files in episodes/ for malformed fenced divs (:::, ::::, etc.)
  Ensure all opening fences have matching closing fences

- If the error mentions missing files:
  Verify that all files listed in the myst.yml toc actually exist

- If episodes/ is empty or missing:
  Episode content has not been written yet. Write episode content before building.

- If myst was recently installed:
  Try restarting your shell or running: hash -r
```

### Build Failure Message — Workbench

After displaying raw build output, print:

```
Build failed. Common fixes:

- If the error mentions missing R packages:
  Install missing dependencies via R's install.packages() or the Carpentries R-universe

- If the error mentions YAML syntax:
  Check config.yaml for syntax errors (missing colons, incorrect indentation)

- If the error mentions Workbench-specific syntax:
  Check episode files for malformed challenge/solution blocks
  Ensure all ::: fenced divs use valid Workbench class names

- If episodes/ is empty or missing:
  Episode content has not been written yet. Write episode content before building.
```

---

## Section 5 — Constraints and Edge Cases

- **Both `myst.yml` and `config.yaml` found:** Halt with the guard-check message from
  Section 1. Do not write any files.

- **Neither `myst.yml` nor `config.yaml` found:** Halt with the guard-check message
  from Section 1. Do not write any files.

- **`episodes/` directory absent or empty:** Display the episode count as `0` in the
  confirmation prompt. Do not halt — the build tool will surface an appropriate error
  during the build step.

- **Jupyter Book 2.0 with `pixi.toml` but pixi not installed:** Halt with the
  "pixi not installed" message from Section 4 before attempting to build.

- **Jupyter Book 2.0 without `pixi.toml` and myst not installed:** Halt with the
  "myst not installed" message from Section 4 before attempting to build.

- **Workbench and R/sandpaper not installed:** Halt with the "R/sandpaper not installed"
  message from Section 4 before attempting to build.

- **User types `no` at confirmation prompt:** Halt and print `Build cancelled.`
  Do not run any build command.

- **Build command exits with non-zero status:** Display raw stderr/stdout from the
  build tool, then print the appropriate build failure message from Section 4.
  Do not attempt to automatically fix or retry. Halt after displaying suggestions.

- **`pixi.toml` exists but has no `build` task defined:** The `pixi run build` command
  will fail with an error from pixi. The raw output will be shown, and the build failure
  message from Section 4 includes a suggestion to check the `[tasks]` section.

- **Episode code imports Python libraries not in `pixi.toml`:** The build will fail
  with `ModuleNotFoundError` or `ImportError`. The build failure message from Section 4
  includes a suggestion to run `pixi add <package>`.

- **Old or malformed config files:** The build tool (myst, pixi, or sandpaper) will
  surface an error. Display the raw error and the appropriate build failure message
  with suggestions.

- **User has both `myst.yml` and a dot-prefixed `.myst.yml` in the project root:**
  The guard check only looks for `myst.yml` (the canonical name). Proceed normally.
  The myst CLI will resolve which file to use according to its own precedence rules.
