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
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer-report, code review round 1

## Changes

Each commit holds the findings named in its subject; groups follow the files the fixes share.

- **F1, F3** (`serverpanes_integration_test.go`): the `AServerKilledAfterItStarted` row waits until `ListSessions` reads the key as no server before it returns the key.
  `TestListServerPanes_ReadsEachStrandsLivenessFromOneListing` waits with `waitForPaneCommand` for the shell-only, titled and untitled panes to run the start shell before it lists; `path/filepath` is imported.
  No red-check: the change adds waits and no assertion.
- **F2** (`windoworder_test.go`): the set-option loop of `TestEnsureShellWindow` requires the `-t` value of an episode-option set to equal `exactSessionWindowTarget(e.SessionName())`.
  Red-checked at tier0: with `windoworder.go:256` reverted to `exactSessionTarget(session)`, both the `OpenWindow` and `AttachArgv` variants of "a failed rename logs one Warn and sets the episode option" failed with `want -t =worktree:`.
- **F4, F7** (`window_test.go`, `window_integration_test.go`): the tier2 `seconds "0"` row and the `tt.seconds != "0"` guard are gone.
  `TestOpenWindow` holds the restored row `AWindowGoneBeforeItsReadBackIsStillOpened`, as the review scripted it.
  The no-session case is the row `ASessionThatIsGoneGetsErrNoSessionAndNoWindow` of `TestOpenWindow_AgainstTheWindowsASessionHolds`, selected by a new `noSession` field, and `TestOpenWindow_WithNoSessionCreatesNothing` is deleted.
  The file header and the table's doc comment follow.
  Red-checked: with the two read-back branches of `OpenWindowIn` disabled, the tier0 row failed (`window @7 read ""`).
  With `requireSessionLocked`'s error ignored, the tier2 no-session row failed (`window_integration_test.go:216`, "can't find window").
- **F5** (`listreconcile_integration_test.go`): the shell window's pane order is read with `list-panes` before the session is killed, `wantBreaks` is built in that order, and both `slices.Sort` calls and their comment are gone.
  The tier2 run passed, so production breaks panes in `list-panes` order.
  Red-checked at tier2: with `slices.Reverse(paneIDs)` added to `moveShellWindowStrandsLocked`, the test failed with `break-pane sources = [%16 %18], want [%18 %16]`.
- **F6** (`overlay_integration_test.go`): the `AnAbsentSessionIsAnError` subtest is deleted.
- **F8** (seven test files): the headers of `remotecontrol_integration_test.go`, `tmuxconf_integration_test.go`, `follow_integration_test.go`, `ownwindow_integration_test.go`, `strand_test.go`, `selvagepane_test.go` and `spawn_test.go` follow the review.
- **F9** (`_lym/landing/summary.md`, not committed since it is a run record): line 24 now reads "A case an existing tier2 test already pinned was deleted rather than moved."
  The design decisions name `TestProbeCapabilityLocked_RunsVersionThenListCommandsThroughTmuxCmd` as a tier2 test and why.
  `lym loom validate-description` answered ok.

A gate finding then flagged the `strand_test.go` header edit of F8, whose sentence wrapped at a clause with a trailing comma.
A follow-up commit splits it into two sentences, one per line.

Every red-check break was restored by editing the production lines back; `git diff` is empty afterwards.
The gate runs: tier0 `TestOpenWindow` and `TestEnsureShellWindow` passed, and tier2 `TestListServerPanes`, `TestOpenWindow`, `TestListReconcilePanesLocked` and `TestReapSession` passed (56 tests).

## Self-check

Four forks ran: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set.
Every fork returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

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
