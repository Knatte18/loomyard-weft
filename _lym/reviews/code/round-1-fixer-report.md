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
---

# Fixer-report, round 1

## Changes

Commits: `a11051c84` (F1, F2, F4, F5, F7), `6e1e80d3d` (F3), `91c4ecf0f` (F6), `f5b7967dc` (self-check follow-ups to F4 and F5).

- **F1:** `fitRefusal` in `forecast.go` skips a window the session alone would take past its bound, over the shorter of its expected time and the window's length.
  The skipped window is judged by the horizon forecast alone.
  The exception is in `fitRefusal`'s doc comment, the package doc, `docs/reference/claude-accounts.md` and the change description.
  Row `ASessionThatAloneOutrunsAnEmptyWindowIsNotHeldToItsFit` added to `TestAccountForecast_FitRefusal`.
- **F2:** `ReserveLaunchRoom` takes the untaken-reservation shortcut only when `expected == 0`.
  With a known time the launch is judged afresh, a refusal keeps the reservation and an admission replaces it.
  Assertions added to the subtest `AReservationNoLaunchTookIsTheLaunchsRoom`.
  The doc comment, package doc, reference doc and change description say so.
- **F3:** `AppendSessionSpan` removes a history whose update fails with `state.ErrDecode` and appends once more.
  Row `AHistoryThatDoesNotDecodeIsStartedAnewByTheNextSpans` added to `TestExpectedSessionTime`, with an `existing` field for the file's prior content.
- **F4, F5:** the seven-day sentences in `docs/reference/claude-accounts.md` and `doc.go` are qualified to the horizon forecast and name the known-time limit.
  The self-check found the same sentence in `template.yaml`, qualified there too, and the `forecast.go` file header names the exemption.
- **F6:** `internal/lymdirs/doc.go` names `UsageDirName` under the hub's `.lym`.
- **F7:** row `ASessionOfOneHourFitsAtFiftyEight` deleted.

Red-checks, each by `lym gate test --tier tier0` with a `-run` filter, which ran 26 tests with 6 failing:
- `TestAccountForecast_FitRefusal/ASessionThatAloneOutrunsAnEmptyWindowIsNotHeldToItsFit` failed with the skip removed: `fitRefusal(5h0m0s)` returned the 120% refusal, want empty.
- `TestClaude_ReserveLaunchRoom/AReservationNoLaunchTookIsTheLaunchsRoom` failed with the `expected == 0` condition removed: the known-time ask was admitted.
- `TestExpectedSessionTime/AHistoryThatDoesNotDecodeIsStartedAnewByTheNextSpans` failed with the repair disabled: `AppendSessionSpan()` returned the decode error.
Each break was restored and `git diff` was empty before the next commit.

The change description passes `lym loom validate-description`.
The `_lym` records, the description included, are not committed by this round.

## Self-check

Forks returned for all four lenses; reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, LOW, F4 link `(#admission)` points at its own section: fixed, the link is dropped.
- fix-proposal, LOW, F3 `os.Remove` runs between two locked updates, so a concurrent repair could be removed: deferred, see below.
- fix-proposal, LOW, F1 skip uses the window's length, so a late window at 50% used with a 24 points an hour session passes on the horizon forecast alone: deferred, see below.
- fix-affected-set, LOW, `template.yaml:24` repeats the seven-day sentence: fixed.
- fix-affected-set, LOW, `accountroom.go:26-34` interface comment: no change, it holds as written and is not contradicted.
- Both lens notes on the `forecast.go` file header: fixed.

## Disputed

None.

## Deferred

- F3 race, from the fix-proposal lens: the first `state.UpdateJSON` has released its lock when `os.Remove` runs, so a concurrent session end could lose a freshly repaired history.
  The history is a cache a fresh machine starts without, so the loss is one span set.
  Closing it needs an update that repairs under one hold of the lock, which is a change to `internal/state`'s API.
  The parent decides whether that is worth its cost.
- F1 late-window case, from the fix-proposal lens: the skip uses the window's whole length, as the finding specifies, which guarantees a launch never waits for ever.
  In a partly elapsed window a session that alone outruns a fresh window is admitted on the horizon forecast alone, even where the remaining window would be overrun.
  Using the time to the reset instead would refuse it until the reset, then admit it in the fresh window.
  The parent decides which semantics the Idea wants.

## Rulings

None.
