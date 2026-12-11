<!-- markdownlint-disable -->

# Hardening Report: buildpacks--github-actions--setup-pack/v6.3.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **buildpacks--github-actions--setup-pack/v6.3.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Resolve pack version' writes a value taken from workflow input to $GITHUB_OUTPUT without cleaning it first. `version` comes from inputs.pack-version (via the PACK_VERSION env var) or from the contents of the file named in inputs.pack-version-file. The explicit pack-version path is never stripped of newlines. The line `echo "version=${version}" >> "${GITHUB_OUTPUT}"` can therefore be used to inject extra output keys with a value like `0.41.0\nfoo=bar`. Fix: before the write, run `version=$(printf '%s' "$version" | tr -d '\n\r')`.

Locations:

- `action.yml:76`

### github-env-injection (severity: high)

Step 'Install pack CLI' copies the inherited process env vars HOME and PATH into $GITHUB_ENV without cleaning them: `echo "PATH=${HOME}/bin:${PATH}" >> "${GITHUB_ENV}"`. In a composite action, the calling workflow controls these values. A newline in either one would inject arbitrary env vars into later steps. Fix: strip the value first, e.g. `safe=$(printf '%s' "${HOME}/bin:${PATH}" | tr -d '\n\r')`, then write it. Better still, write `$HOME/bin` (cleaned the same way) to $GITHUB_PATH.

Locations:

- `action.yml:88`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

I fixed both findings in action.yml and left everything else alone. In the 'Resolve pack version' step, `version` now has newline and carriage-return characters stripped (printf | tr -d '\n\r') before it is written to $GITHUB_OUTPUT. In the 'Install pack CLI' step, the value "${HOME}/bin:${PATH}" is stripped the same way into a variable, safe_path, before it is written to $GITHUB_ENV. That step still writes the full PATH through $GITHUB_ENV, as upstream did, rather than switching to $GITHUB_PATH, so later steps see the same PATH as before. Neither change was run or tested; I only edited the file.

