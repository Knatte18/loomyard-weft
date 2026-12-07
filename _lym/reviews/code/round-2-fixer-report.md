---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

F1, as the review's `fix` proposes, in `497b2d341`:

- `runBuild` is the merge base's single run again, and its file header and doc with it.
- The rerun's lines are gone from `doc.go`, `cli.go`, `run.go`, the three gateslot Go files, `template.yaml`, `docs/dotnet-hub.md`, `docs/overview.md` and `pattern/PATTERN-gate-slot.md`.
- The crash-once stand-in and its step in `TestGateTest_LiveFlowsOverOneHub` are gone, recorded as a `Loosened-Check` line.
- The Fatalf in `TestGateRedFirst_Dotnet` now says the build, or the test run and its rerun.
- `_lym/landing/summary.md` describes what remains, and `lym loom validate-description` passes.

From the self-check, in `9f96d3f32`: `crashSignalOf` moved to `redfirstdotnet.go`, which leaves `build.go` identical to the merge base.
The summary now says which build crashes red-first names.

The unverified fact in F1's `fix`: no run forced a CLR crash, so the crash check in `TestGateRedFirst_Dotnet` is not red-checked.
Its condition is unchanged and only its message was reworded.

## Checks

- Tier1 over `internal/gatecli`, `internal/gateslot` and `cmd/lym`, after the revert: 2149 passed, 2 failed, 4 skipped.
  The failures were `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and its subtest, whose output holds `Internal CLR error. (0x80131506)`.
  That test is untouched by this branch and passed on a filtered rerun (50 of 50).
- The same run reported time-budget findings for `cmd/lym` (139.4s, re-run 121.8s, budget 60s) and `internal/gatecli` (233.0s, budget 110s).
  The `gatecli` time includes the crashed test (216.9s).
  Neither package gained a test from this round.
- After the helper move: `go vet ./internal/gatecli` passed, and the filtered tier1 run passed 47 of 47.

## Self-check

- fix-code-correctness, MEDIUM, a build killed by a signal reads as exit 1 and is not named a crash: fixed-differently.
  The review orders the switch back to `exitCodeOf`, so the summary's claim is narrowed instead.
- fix-consistency, MEDIUM, the same defect: merged with the line above.
- fix-proposal, MEDIUM, the same defect: merged with the line above.
- fix-affected-set, LOW, the same defect: merged with the line above.
  The Fatalf stays, since it prints only when a crash was recognised.
- fix-proposal, LOW, `crashSignalOf` sits in a file with no caller of it: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this session as a message or decision notice.
