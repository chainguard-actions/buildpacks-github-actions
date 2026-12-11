<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-tools/v6.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-tools/v6.3.0** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub expressions are inserted directly into the run: script of the composite step. Offending lines: `CRANE_VERSION=${{ inputs.crane-version }}` (line 32) and `YJ_VERSION=${{ inputs.yj-version }}` (line 46). The caller sets these input values, and they are substituted into the script before the shell parses it, so a value like `1.0; malicious-cmd` runs as a command. Fix: pass them through env: (e.g. CRANE_VERSION: ${{ inputs.crane-version }}) and reference them as "$CRANE_VERSION" with double quotes.

Locations:

- `action.yml:32`
- `action.yml:46`

### github-env-injection (severity: high)

`echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"` writes the inherited HOME and PATH variables to $GITHUB_ENV without sanitizing them first. Both are inherited process env vars that this script did not set. Composite actions inherit env from the calling workflow, so these count as workflow-controlled (case e). A newline in either value could inject extra environment variables. Fix: clean the value first with `safe=$(printf '%s' "${HOME}/bin:${PATH}" | tr -d '\n\r')`, then write `echo "PATH=$safe" >> "$GITHUB_ENV"`.

Locations:

- `action.yml:26`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.crane-version }}" appears directly in run: block of step "Install additional buildpack management tools"; move to env: map

Locations:

- `action.yml:32`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.yj-version }}" appears directly in run: block of step "Install additional buildpack management tools"; move to env: map

Locations:

- `action.yml:45`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection

**Notes:**

I fixed all four findings in action.yml. I haven't run the action since the edit.

- **Script injection (crane-version and yj-version):** The two inputs no longer go straight into the shell script. They are now passed through the step's env: block as INPUT_CRANE_VERSION and INPUT_YJ_VERSION. The script sets CRANE_VERSION="${INPUT_CRANE_VERSION}" and YJ_VERSION="${INPUT_YJ_VERSION}", so the rest of the script is unchanged.
- **PATH written to $GITHUB_ENV:** Newlines and carriage returns are now stripped from "${HOME}/bin:${PATH}" with tr -d '\n\r' before it is written to $GITHUB_ENV.

