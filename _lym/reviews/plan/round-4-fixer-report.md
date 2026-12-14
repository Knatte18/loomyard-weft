---
dispositions:
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
---

## Changes

All in `_lym/plan/08-gitshim-run.md`.

- **F19:** `internal/gitshim_test#TestMain` moved from **Create** to **Edit**.
  The `TestMain` paragraph of **Test** now edits card 7's file: the marker dispatch comes before `tmuxkit.Main`,
  and the other path calls `gitkit.HermeticGitEnv()` and then `os.Exit(tmuxkit.Main(m))`.
- **F20:** `Run` reads the working directory with `lymcwd.Getwd()`, listed under **Uses**.
  `internal/lymcwd#enforcementAllowlist` and `cmd/lym#excludedModules` are under **Edit**,
  and a **Guard allowlists** paragraph states each entry's key and reason.
  **ImpactSummary** names the two entries.
- **Self-check follow-up:** `pattern/PATTERN-cwd-resolution.md` is under **Edit**,
  and **Docs and pattern** states the exception its `--show-toplevel` ban gains for the shim.
  Its `PATTERN.md` entry line is unchanged, so the overview's `## PATTERN changes` gets no line for it.

`lym loom validate-plan` reports `ok` after the edits, with informational findings only.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal, LOW (the allowlisted `--show-toplevel` read contradicts the `PATTERN-cwd-resolution` background): fixed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
