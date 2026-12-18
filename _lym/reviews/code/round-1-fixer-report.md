---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1, F2, F3 (commit `35cf9afc5`, `internal/shuttlecli/cli.go`, `internal/shuttlecli/run.go`):
  - `runCmd`'s Long help gained "A session that died stalled on an API error ends died, deathCause api-error." after the api-error sentence.
  - The Long help's line "the viewer where it is. --anchor hidden is refused." now ends at "the viewer where it is.", to stay under `maxLongBytes`.
  - The six run-verb lines left the `cli.go` file-level header.
  - The skill-loading, engine-refusal and `--anchor hidden` lines now sit in the `run.go` header, and the died/api-error lines were dropped from the header since the Long help carries them.
  - The skill-retry line follows F3: a skill the session reports missing is asked for once more; any skill still unloaded, unknown to the provider or not confirmed in time is skipped with a logged warning.
- F4 (commit `59a347095`, `internal/shuttlecli/cli_test.go`): `TestRunCmd_FocusFlag` renamed to `TestRunCmd_FlagsReachSpec`, and its doc comment opens with the new name.

No test was added or its assertions changed, so no red-check applies.
`lym gate test --guards ./internal/shuttlecli ./cmd/lym` passed (tier0 654 passed, 0 failed; guard tier0 359 passed; guard tier1 5 passed), which includes the clitree Long size check.
`lym loom lint-comments` reported ok.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
