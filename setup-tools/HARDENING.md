<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-tools/v6.2.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-tools/v6.2.5** was hardened automatically. 4 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): GitHub Actions expressions are placed straight into the composite run: script. The offending lines are `CRANE_VERSION=${{ inputs.crane-version }}` (line 32) and `YJ_VERSION=${{ inputs.yj-version }}` (line 45). The values are also unquoted. Because the template is filled in before bash parses the script, a crafted input such as `1; malicious-cmd` runs as a command. Fix: pass the inputs through env: (e.g. CRANE_VERSION: ${{ inputs.crane-version }}) and refer to them as "$CRANE_VERSION" / "$YJ_VERSION" in double quotes.

Locations:

- `action.yml:32`
- `action.yml:45`

### github-env-injection (severity: high)

The composite run: block writes `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"` using the inherited process env vars HOME and PATH. The script never sets them, so the calling workflow controls them, and nothing strips newlines before the write. A value with an embedded newline could add extra variables to GITHUB_ENV. Fix: clean the value first, e.g. `safe=$(printf '%s' "${HOME}/bin:${PATH}" | tr -d '\n\r')`, then write `PATH=$safe`. Adding "${HOME}/bin" to GITHUB_PATH after the same cleanup also works.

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

**Fixes applied:** script-injection, static-inline-injection, github-env-injection

**Notes:**

Moved inputs.crane-version and inputs.yj-version out of the run: script into the step's env: block as INPUT_CRANE_VERSION and INPUT_YJ_VERSION, and assigned them double-quoted (CRANE_VERSION="${INPUT_CRANE_VERSION}", YJ_VERSION="${INPUT_YJ_VERSION}"). The PATH value written to GITHUB_ENV now has CR and LF stripped with tr before the write. Under pipefail, if that pipeline fails the step stops, same as before. Nothing else in the script changed. I edited action.yml only and didn't run the action to test it.

