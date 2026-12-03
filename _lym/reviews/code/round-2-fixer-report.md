---
dispositions:
  - id: F1
    disposition: fixed
---

# Fixer report, code round 2

## Changes

- F1, commit `3167095fc`: `accountForecast.refusal` refuses an account whose seven-day window is at 100 % while pacing is on.
  The refusal doc comment, the `forecast.go` header, `doc.go`, the template comment, `docs/reference/claude-accounts.md`
  and `docs/overview.md` say that the seven-day forecast refuses no session but a window at its limit does.
  The change description says the same, and `lym loom validate-description` passes.
  - Red check: `TestAccountForecast_Refusal/ASevenDayWindowAtItsLimitRefuses` failed with `refusal() = ""`
    when the bound was changed from `>= 100` to `> 100`.
- Self-check, commit `04f2fd4f0`: the `ReserveAccount` doc comment states the seven-day limit and the fallback cap.
- Self-check, commit `390e8bb56`: with pacing on, `orderCandidates` ranks a refusing account with a spent week after the other refusing ones.
  The new `accountForecast.weekSpent` holds the rule, and `doc.go` and `docs/reference/claude-accounts.md` state the order.
  - Red check: `TestOrderCandidates/ASpentWeekRanksAfterAnotherRefusingAccountWhateverItsTotal` failed with
    `orderCandidates() = [1 2], refused [1 2]` when `weekSpent` was set to `false`.
- The change description gains a sentence on the new pick order and a Tests bullet for the ordering row,
  and its Tests section says that a full seven-day window still refuses.
- Gate finding, commit `791150d39`: the `orderCandidates` doc comment added in `390e8bb56` wrapped mid-sentence in `pickorder.go`.
  It is now two sentences, one per line.

`lym gate test ./internal/shuttleengine/claudeengine` passed after the last code change.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the `ReserveAccount` doc comment omits the seven-day limit: fixed.
- fix-consistency, LOW, the change description's Tests bullet reads as if a full seven-day window no longer refuses: fixed.
- fix-affected-set, MEDIUM, the `ReserveAccount` doc comment (same as above): fixed.
- fix-proposal, MEDIUM, a spent-week account can still rank first when no account admits: fixed.

## Disputed

## Deferred

## Rulings
