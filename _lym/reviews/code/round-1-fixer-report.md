---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Asserted the config refusal line per refusal row, as proposed; dropped the KeepLimits row. After the call's slot wait starts, the pool has already read its limits once, so a read that fails later falls back to those limits with or without KeepLimits, and the row would pass with the call deleted. KeepLimits only matters between the config load at the call's start and the first acquire, which no test helper can pin without a time-dependent seam."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer-report, code review round 1

## Changes

Seven commits, one per finding or group.
`_lym/landing/summary.md` is a change description outside the commits.

- **F1** (`feae3814b`, `040ef26fa`):
  - `configengine.ConfigWriterPath` names `config-writer.json` in the scratch dir.
  - `RefusalOfNewerBuild` reads it in place of the build stamp.
  - `hubreconcile.recordConfigWriter` writes the running build's identity once `reconcileHubWide`'s commit lands without a skip, before the pair walk.
    A failed write is logged as a warning.
  - The `configengine` doc, `PATTERN-config-layers.md`, `BuildStampPath`'s doc and the change description name the writer file.
  - `TestRefusalOfNewerBuild` writes the new file.
  - `TestEnsure_MidMergePairIsLeftAloneAndRetried` asserts the writer file after a walk that skipped a pair.
    `TestEnsure_UnreachableBoardRemoteSkipsHubWideConfigAndLeavesStampAbsent` asserts it is absent after a skipped hub-wide write.
    Both remove the file a forged hub leaves before the walk.
  - Added through a fork finding: `recordConfigWriter` keeps a file that names a newer build (`configengine.ConfigWriterIsNewer`), so an older build's walk never erases it.
    `TestConfigWriterIsNewer` pins the predicate.
- **F2** (`19002aca7`): the refusal table of `TestGateTest_Scenario` gains `wantConfigRefusal`.
  The two rows for a config that does not load assert `gateslot.FindConfigRefusal` finds the line.
  The other rows and the standalone worktree with no `gate.yaml` assert it does not.
- **F3** (`0fdc60459`): `LoadConfig` classes both refusal arms through `classRefusal`.
  A `*configengine.NewerBuildError` returns bare, without the config fix; any other refusal keeps its way forward as before.
- **F4** (`7f50c6f68`): `Pool.warnedKept` makes the fallback warn once per run of failed reads and resets on a successful read.
- **F5** (`b37a17c1d`): the `GateSlots` doc names the kept-limits fallback.
- **F6** (`ffd8a07cc`, `040ef26fa`): the unjudged-result docs name the gate config refusal at every site the review listed, and at `internal/landingshed/prreview.go` and `internal/landingshed/doc.go`, which the review did not list.
- **F7** (`ac1f995b9`): the reflection stencil's build-skew sentence covers a config the run's lym read.
- **F8**: the change description's blast radius reads `loom`.
  `lym loom validate-description` passed after the last edit.
  The description's build-skew paragraph, design decisions and test list now match the writer file and the other changes.

## Gate repair

The gate refused the round for comment lines that wrapped mid-sentence.
Seven comments were rewritten one sentence per line, in `internal/configengine/doc.go`, `internal/configengine/newerbuild.go`,
`internal/gatecli/test_integration_test.go`, `internal/gateslot/config.go`, `internal/hubgeom/gateslots.go`,
`internal/landingshed/fixerrun.go` and `internal/webstercli/verify.go`.
Their wording is otherwise unchanged, bar the `fixerEndGateHalt` comment, which now lists the unjudged kinds in a sentence of its own.
The repair is committed on its own.

## Red-checks

- `TestRefusalOfNewerBuild/NewerBuildReconciled`: failed with `RefusalOfNewerBuild` reading `BuildStampPath` again: `want a NewerBuildError true`.
- `TestEnsure_MidMergePairIsLeftAloneAndRetried`, both rows: failed with the `recordConfigWriter` call removed: the writer file was absent.
- `TestGateTest_Scenario`, rows "a gate.yaml value below 1 names lym config gate" and "a machine tier_parallel below 1 names both files and both ways forward": failed with the `ConfigRefusalLine` print removed: `config refusal line ... = false; want true`.
- `TestConfigWriterIsNewer`, rows `RunningBuildWrote`, `OlderBuildWrote` and `NoWriterFile`: failed with the result of `ConfigWriterIsNewer` negated.
- Not red-checked: the absence assertion of `TestEnsure_UnreachableBoardRemoteSkipsHubWideConfigAndLeavesStampAbsent`.
  It failed once on the file a forged hub left, which the test now removes first, and passed after.
- Not red-checked: the `recordConfigWriter` guard that keeps a newer build's file.
  A test binary's `buildvcs.Running()` carries no commit time, so no hubreconcile test can reach it; `TestConfigWriterIsNewer` pins the predicate it calls.

Every break was restored, and `git diff` was empty after each.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW: `_lym/landing/summary.md` lines for the stamp and the test list were stale; fixed.
- fix-consistency, LOW: the description omitted the F3 and F4 behaviours and the new assertions; fixed.
- fix-consistency, LOW: `BuildStampPath`'s doc could pass for the classing source; fixed with a clause.
- fix-proposal, MEDIUM: an older build's walk overwrote a newer build's writer file, which loses the build-skew class; fixed with `ConfigWriterIsNewer` and its guard.
- fix-proposal, LOW: the description's stamp wording; same fix as the consistency LOW above.
- fix-affected-set, LOW: `internal/landingshed/doc.go` kept the old enumeration; fixed.
- fix-affected-set: F2, F3, F4, F5 and F8 left unchecked, as single-site changes.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
