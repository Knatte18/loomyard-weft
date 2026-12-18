```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens review of the diff's changed functions and branches in `internal/shedadapters`.

**Cases run, per function or branch**

- `markGateRetired`, round 1, no snapshot record: `updateRoundSnapshot` starts from the zero value, sets `GateRetired`, and writes. **Correct.**
- `markGateRetired`, the write fails: the failure is logged and the mark is not written. The next call then refuses, as before the change. This matches its doc. **Correct.**
- `gateRetired`, record absent: `readRoundSnapshot` returns the zero value with no error, so it reads false. **Correct.**
- `gateRetired`, the read fails: the failure is logged and reads as false, so the call refuses. **Correct.**
- `Call`'s new branch, round 1 archived by the gate-failed exit and the mark set: `highestCompleteRound` gives 0, so round is 1. No acceptance record, mark true. The cancel check runs, then it returns Stuck with BudgetExempt and an empty Path. `run.go:442` skips the budget comparison for an exempt Stuck, so the resumed run routes to OnStuck. **Correct.**
- Same branch with round 2, where round 1 is complete and judged: the mark is per round, and round 2's mark is the one read. **Correct.**
- Same branch with ctx cancelled: `cancelErr` returns before the log line and the hand-on. The order matches the unjudged hand-on. **Correct.**
- `Call`'s clear at line 381: it clears in the same locked write as `DecisionsRouted`, after the live-fixer probe and the fans refusal. **Correct for the spawn path, but see F1.**
- `fixedExit` gate-failed exit: the mark is written only on the non-terminal failed-gate branch. The terminal halt keeps the review, and the passed exit is unchanged. If archiving fails, the review stays accepted, so the mark is never consulted and the next fix clears it. **Correct, but see F2 for the cancellation sub-path.**
- `errorExit` changed-review exit: it never sets the mark. A live-fixer resume reaching it implies an earlier call of this round passed line 381 and cleared the mark. **Correct.**
- Stale mark across a fresh review of the same round number: `recordRoundStart` keeps an existing record (`burlerreview.go:233`), so the mark survives the re-review of round 1 until the next fix's line 381 runs. This holds on the accepted path, but one path archives the round before line 381 (F1).

**Findings**

**F1 — LOW, design** — `internal/shedadapters/burlerfix.go:372`
- **Summary:** A stale `GateRetired` mark survives the fans refusal, so the next call hands the round on instead of refusing it.
- **How it happens:**
  - The gate-failed exit marks round 1. The Bouncer re-reviews round 1, and `recordRoundStart` keeps the existing record with the mark (`burlerreview.go:233-235`).
  - The fix row then takes the `unrecorded` fans refusal. `archiveRound()` runs at line 373, before the clear at line 381.
  - A resume of the fix row finds no accepted review and the stale mark. It returns the BudgetExempt hand-on instead of the "no accepted review" refusal.
- **Why it matters:** This contradicts `Call`'s doc at line 286, which says a round with no accepted review is refused unless a failed gate retired it; this round was retired by the fans refusal, not the gate. The summary also says a round retired for any other reason is still refused.
- **Impact:** small, since the hand-on leads to a fresh review, which is also what the refusal's way forward leads to.
- **Evidence:** `burlerfix.go:372-381`, `burlerreview.go:226-235`.
- **Fix:** clear the mark before any exit that archives the round on another ground. One way is to move the `GateRetired=false` write ahead of the `unrecorded` refusal, after the probe.

**F2 — LOW, design** — `internal/shedadapters/burlerfix.go:512`
- **Summary:** A gate failure observed together with a cancellation is never counted against the budget.
- **How it happens:**
  - `markGateRetired` runs before `cancelErr`. On a cancelled context the exit returns an error and no Stuck.
  - The engine pauses at `run.go:385-400`, writing no history entry, and current_producer stays on the fix row.
  - The resume's call reads the mark and returns a BudgetExempt Stuck, so this gate failure never spends a unit of the row's budget.
- **Why it matters:** The commit message and summary say the failure "was already counted by the budget-capped entry", which does not hold on this path. Before the change the same path refused on resume.
- **Evidence:** `burlerfix.go:511-515`, `run.go:385-400`, `run.go:442`.
- **Fix:** either write the mark only after the cancel check, and let the cancelled path refuse as before, or accept the uncounted unit and state the cancellation case in `fixedExit`'s doc.

**Tool calls:** none. I made none and created no throwaway repository.
