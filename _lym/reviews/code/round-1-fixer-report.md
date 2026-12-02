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
    disposition: fixed-differently
    reason: "The review's line numbers were two lines off (905 and 1840 in the file). The accounts-block sentence for line 1840 is as proposed; for the status description the sentence says the verb prints the same accounts block the window draws, placed before the adopt check items."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1: `docs/reference/claude-accounts.md` names every `claude.pacing` key in full under Admission, Order and Settings; the `--set pacing.<key>` command line is unchanged. Commit `claude-accounts: fix F1`.
- F2: `accountverbs.go` uses `fiveHourWindow` and `sevenDayWindow` in `accountWindows`, `statusLineWindowLengths` and `statusBarWindowLabels`. Commit `claudeengine: fix F2`.
- F3, F8, F12, one commit as they share `doc.go` and the change description:
  - `reserveLaunch` and its calls in `claudeengine.go` and `command.go` are removed, with the now-unused `logger` import of `sessionledger.go`.
  - `recordLaunch` drops a reservation only when the stamp's merged `LastActivity` is not zero; its comment and `doc.go` say so.
  - `AReservationHoldsUntilItsLaunchsFirstStamp` seeds the reservation with `updateCacheRecord(ledgerPath(machineDirOf(...)))`, checks a stamp with no activity keeps it, and a stamp with an activity stamp drops it.
  - The reservation paragraph is gone from `_lym/landing/summary.md`, and its blast radius reads `launches`; `lym loom validate-description` answers ok.
  - The change description is under `_lym` and is not committed by this round.
- F4: `accountswitch.go` doc comment names the first unblocked logged-in account of the candidate order.
- F5: `template.yaml` comment on `account` names the forecast pick of `claude.pacing`.
- F6: `docs/overview.md` carries the accounts block in the status description and below the dobby.
- F7: `AccountAuto` comment in `beamsetting.go` names the forecast pick.
- F9: `accountUsageOf` shows `window.used`; `ResetsAt` and `ReadAt` stay from the reading.
- F10: `TestClaude_PickAccount_RecordsThePick` expects the literal `weekly_spend` and `window_room`.
- F11: `beamcli/doc.go` and the status help in `cli.go` say status starts nothing and writes only what reading the accounts writes.
  A fork found the beam command's top-level help in `cli.go` still said status changes nothing, now `which starts nothing and changes no beam state`.
- The `doc.go` sentence that F8 changed was over 120 characters, and a gate then flagged its comma break as a wrapped line.
  It is now two sentences, one per line: the first stamp that carries activity drops the reservation, and one never dropped lapses after ten minutes.

Red-checks, through `lym gate test` at tier0:

- `TestClaude_RecordStatusLineStampsTheLedger/AReservationHoldsUntilItsLaunchsFirstStamp`, with the `IsZero` condition removed from `recordLaunch`, failed at `sessionledger_test.go:151`: "reservations after a stamp with no activity = map[]; want L1 alone, still held".
- `TestClaude_PickAccount_RecordsThePick`, with the factor name `weekly_spend` changed to `weekly_spendX`, failed at `pickorder_test.go:113`, on the pick's refusal of the unknown factor before it reached the assertion.
  The renamed factor made the expected literal and the code disagree, so the test fails as intended.
- Both breaks were restored, and `git diff` was empty before the next step.

The gate over `claudeengine`, `beamcli`, `beamsetting` and `dobbyengine` passed before the self-check, and `go vet` of `beamcli` and `claudeengine` passed after its follow-ups.

## Self-check

- fix-code-correctness: returned no findings.
- fix-consistency: LOW, `doc.go` line over the limit — fixed.
- fix-affected-set: LOW, the beam command's top-level help still says status changes nothing — fixed.
- fix-affected-set: F6 search not run, F8, F9, F10 and F12 not sets — no finding.
- fix-proposal: LOW, F9 shows 0% used beside the old reading's reset and read age — disputed, every fix worse: the reading's reset and age are facts `windowFactText` prints (`accountadmit.go:129`), and dropping them loses them; the review asked to keep them.
- fix-proposal: LOW, a reservation of a launch whose stamps carry no activity may outlast ten minutes — disputed, premise false: `openReservations` reads only reservations `open` at now (`forecast.go:42`, `forecast.go:249`), and `reservationLapse` is ten minutes (`forecast.go:25`).
- fix-proposal: no finding for F1, F2, F3, F4.

## Disputed

- fix-proposal's F9 finding: ground `every fix worse`, evidence `internal/shuttleengine/claudeengine/accountadmit.go:129`. The finding proposes no change beyond what the review asked, and the review asked to keep `ResetsAt` and `ReadAt`.
- fix-proposal's F8 finding: ground `premise false`, evidence `internal/shuttleengine/claudeengine/forecast.go:42` and `internal/shuttleengine/claudeengine/forecast.go:249`.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
