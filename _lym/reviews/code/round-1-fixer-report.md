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
  - id: F5
    disposition: fixed
---

## Changes

Commits, in order: `e5997938c` (F1), `2cd57029b` (F2, F3, F4, F5, one group: they share `doc.go` and the resume integration test) and `6bcd1e7c1` (self-check).

- **F1.**
  - Deleted `DeclaredPlaceholders` from `internal/tenting/tenting.go`.
  - Rewrote the `readGrantsSections` doc comment so it stands alone.
  - `pattern/PATTERN-sole-parsers.md` now names `ForAgent` alone as the grants file's parser.
  - A grep of the whole tree finds only the test row name `SetsTheDeclaredPlaceholdersAlone`, a string.
- **F2.**
  - Added `ErrPaneScopeRequired` in `internal/reedengine/panememory.go`.
  - `settleUncappedPaneLocked` wraps it beside the cause with two `%w`, and keeps the substring `requires its pane to run in a scope of its own`.
  - The resume loop in `lifecycle.go` logs such a refusal at Warn with the strand's guid and name, skips that strand and goes on.
  - `Resume` returns the refusals joined after the final `reconcileApplyPersistLocked`, beside the result it already set.
  - Every other launch error still aborts.
  - Callers read: `reedcli/resume.go` and `battencli/wire.go:1397`.
  - Both treat a non-nil error as failure, which fits a refusal; `battencli` fails loudly, and the CLI change is under "Self-check" below.
  - Test: the resume subtest of `TestStrandOps_RealTmux` (tier 2) adds a `ScopeRequired` strand before the unfinished one.
  - Its scope starts at the add and fails at the resume, and the test asserts the `ErrPaneScopeRequired` error, the refused strand kept with no pane, and that the strand after it still launches.
- **F3.**
  - `reviveLine` now answers `confinement.GitCheck` for a tented revival and false otherwise.
  - `reviveRecordingTented` and `RevivalWrap` carry it, so the rewrite's signature is `func(strandGUID, line string) (string, bool, error)`.
  - The reed engine's `revivalCmd` returns the mark and keeps the stored one when no rewrite is installed.
  - `launchRevivedLocked` sets `strand.ScopeRequired` from it before `launchStrandLocked`.
  - The three `SetRevival(RevivalWrap(...))` sites compile unchanged, since they pass the function through.
  - Updated the doc comments of `SetRevival`, `Strand.ScopeRequired`, `RevivalWrap`, `reviveLine`, `reedengine/doc.go` and `shuttleengine/doc.go`, and the summary's design-decision bullet.
  - Tests: `TestRevivalCmd` gains three rows and a `wantScopeRequired` field.
  - `TestRevivalLine` gains a row under a Bolt policy that holds `git_check`, and every row now asserts the mark.
  - The `SetRevival` stubs and the other `reviveLine` callers in tests take the new return.
- **F4.** Moved the `ScopeRequired` sentence in `reedengine/doc.go` after the paragraph's last sentence, so "Such a pane" refers to the uncapped pane again.
- **F5.**
  - Merged the refusal test into the uncapped-launch table, as two rows with a `scopeRequired` field: `ARequiredScope_TheShellPidCannotBeRead` and `ARequiredScope_TheUserManagerCannotCapThePane`.
  - They assert the refusal wrapping `ErrPaneScopeRequired`, one `kill-pane`, no `send-keys` and an empty `PaneID`.
  - Renamed the merged test `TestLaunchStrandLocked_APaneThatCannotBeCapped` and deleted the separate test.
  - The file header already covered both outcomes.
- **Summary.** `_lym/landing/summary.md` is updated for F2, F3 and F5 and the CLI change, and `lym loom validate-description` answers ok. It is left uncommitted, as the loop owns `_lym`.

Checks: `lym loom lint-comments --base c6d2abb3f` is ok, `gofmt -l` and `go vet` are clean over the changed packages, and tier0 passes over `tenting`, `reedengine`, `shuttleengine`, `reedcli`, `areacli` and `battencli`.
`TestStrandOps_RealTmux` passes at tier 2.

Red-checks, each break made in the tree, run through `lym gate test`, shown failing, then restored.
`git diff` after the restore shows none of the break lines.

- `TestRevivalCmd/RewrittenToldTheStrandsGUIDAndMarkedByTheRewrite` failed when `revivalCmd` returned a false mark for a rewrite that answered true.
- `TestRevivalLine/AGitCheckPolicyRequiresThePanesScopeWhateverTheStrandLaunchedUnder` failed when `reviveLine` returned false in place of `confinement.GitCheck`.
- Both `TestLaunchStrandLocked_APaneThatCannotBeCapped/ARequiredScope_*` rows failed when the refusal error dropped `ErrPaneScopeRequired`.
- `TestStrandOps_RealTmux/ResumeDropsAFinishedStrandAndRelaunchesAnUnfinishedOne` failed, with only that break in place, when the resume loop returned on a refusal instead of continuing: the unfinished strand after it was not launched.

## Self-check

Forks run: fix-code-correctness, fix-code-consistency and fix-proposal.
All three returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.
None created a throwaway repository.

- fix-code-correctness, MEDIUM: `reedcli/resume.go` treats a joined refusal error as total failure, drops the result and skips the watchdog. Fixed with my own change, below.
- fix-proposal, MEDIUM: the same `resume.go` defect, as the consequence of F2's joined error. Merged with the one above and fixed the same way.
- fix-code-consistency, LOW: the same `resume.go` gap, and its `Long` help does not describe the partial result. Merged with the one above; the help text is updated.
- fix-code-correctness, LOW: the refused strand stays non-live after the integration subtest. Fixed: the subtest's comment now says it stays refused and non-live, so no later step may count on a resume that launches nothing.
- fix-proposal, F1, F3, F4 and F5, and fix-code-consistency, F1 and F3 set checks: no findings.

Own change for the merged `resume.go` finding, which the fork's two alternatives named:
`reedcli/resume.go` now spawns the watchdog when the error wraps `ErrPaneScopeRequired`, and reports the refusals with the counts of the strands it resumed.
Only refusals come back wrapping the sentinel, since every other launch error returns at once without being joined.
I did not carry the refusals in `ResumeResult` with a nil error, because that would turn a refusal into a success for `battencli`, which must fail loudly.
`battencli/wire.go:1397` is unchanged.
This verb change has no test: the CLI holds the concrete engine, and no seam forces a refused launch there.

## Disputed

None.

## Deferred

None.

## Rulings

None reached me.
