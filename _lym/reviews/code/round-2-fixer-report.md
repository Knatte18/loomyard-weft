---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, commit `d5be0642c` (`loomshed: fix F1`):
  - `internal/loomshed/samplersession.go` `ensureSession` sets `spec.RowName = r.name` before `StartSession`, so the Sampler-Session row's interactive agent records its row name on a first start, a resume and a restart.
  - `internal/loomshed/samplersession_test.go`: `fakeSamplerSessions` records each started spec's `RowName`, and the "first entry starts one session and records it" row of `TestSamplerSession` asserts it equals `NameSamplerSession`.
  - Red-check: with the `spec.RowName = r.name` line removed, `lym gate test ./internal/loomshed -- -run '^TestSamplerSession$'` ran and failed that row with `started row names = [""]`; with the line restored it passed, 23 of 23, and `git diff` showed only the intended line.
- `_lym/landing/summary.md` (outside the commit, as `_lym` is the loop's record):
  - Added the Sampler-Session bullet under "The row name is filled where a run spawns a session".
  - Replaced the stale `claudeengine/statusline_test.go` sentence with one naming `TestPrepare_ExportsTheResolvedAccount` in `claudeengine/accountenv_test.go`.
  - `lym loom validate-description` returned ok.

## Self-check

Four forks ran, each returned a report, and none had a finding:

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
