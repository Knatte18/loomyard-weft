```yaml
lens: guard-reach
outcome: reported
```

I reviewed the guard-reach lens: whether each branch or arm the cards add can be reached from a real entry point, and whether a guarded site recurs on a path the card leaves out.

**Per guard: reachable or not**
- Card 3 `wakeRestarts`, count above 0: **not reachable.** The caller reads the stamp only when `RepairCount > 0` (drive.go, `facts`).
- Card 3 `wakeRestarts`, "a counted re-step exists": **not reachable.** `repairCount > 0` forces `lastRestepAt` to report found, since both use the same filter (driverules.go:271-292).
- Card 3 `wakeRestarts`, failing read, no stamp, gap: reachable.
- Card 11 `decideOutcome`, every arm (cancelled pause, failed call, reroute with no `OnReroute`, reroute, capped reroute, halt, budget halt, routed Stuck, awaiting, terminal Done, routed Done, yield, unrecognised outcome): reachable through `stepLocked` (run.go:391-536, reroute.go:47-80).
- Card 12 `resumeMarks` and `resumeWriteDue`, every branch: reachable (persist.go:130-137, run.go step 3b).
- Card 18 `stepRefusal`, locked-check, busy and producer arms: reachable after a `shed.Step` error (step.go).
- Card 18 `decideChildStop`, every answer: reachable. Its "check the driver's class" step **recurs at a nil `LeavesToDriver` that the card does not guard** (loop.go:530).
- Card 19 `decideExitEvidence`, all kinds: reachable. The "recorded boot id empty" row is reached when `loopExitEvidence` gets `""`.
- Card 25 `decideAwait`, every step: reachable (dependencyawait.go:156-238).
- Card 26 `liveRound`: reachable.
- Card 27 `implementerBlocks`: reachable.
- Card 28 `decideRedFirstExempt`, all steps: reachable (redfirstgate.go:183-221).
- Card 28 `decideRedFirstRun`, "failed run, exit 5 fails": **not reachable as written.** That state hits the unjudged-exit pass arm.
- Card 28 hold verdict: reachable from `arrival`. **The same verdict also reaches `final`, which the card leaves unhandled.**
- Card 33 `decideUnconverged`, every arm, including the hard-cap retire: reachable.
- Card 33 `decideUndecided`, every arm: reachable.
- Card 33 `decideSoftCap`, unreadable ledger: **reachable only through a race.** The ledger was parsed before `settle`.
- Card 33 `decideSoftCap`, all other arms: reachable.
- Card 34 `decideDecisionRoute` and `decideDecisionAccept`, every arm: reachable (bouncerdecision.go:180-310).
- Card 35 `decideEntry`, `decideJudgeEnd`, `decideSettleVerdict`: reachable.
- Card 36 `decideWebster`, `decideLead`: reachable.
- Card 36 `decideHalf`: **a fork-count mismatch on the second attempt, and one during a resume probe, are reachable and have no arm.** Both fall to "unrecognised".

**Findings**

1. MEDIUM, consistency, `_lym/plan/36-shedadapters-producer-rules.md`.
   - The answers of `decideHalf` have no arm for two reachable fork-mismatch states:
     - A second-attempt mismatch fails today through `forkMismatchError(..., priorErr, runErr)` (burlerreview.go, just before line 481).
     - A mismatch while resuming in `probeLiveReview` respawns today (burlerreview.go `probeLiveReview`, the `ErrClusterForksMissing` branch that returns false).
   - The card's list sends both to "anything else is unrecognised", which changes behaviour.
   - Fix: add an arm for a later attempt's fork mismatch (fail as a fork mismatch) and one for a resume probe's fork mismatch (respawn), each with a row.

2. MEDIUM, consistency, `_lym/plan/28-loomshed-redfirst-rules.md`.
   - The `decideRedFirstRun` rows have a failed run with exit 5 "failing". But 5 is `gateslot.RedFirstUnjudgedExit` (gateslot/redfirst.go:24).
   - A failed run with exit 5 that neither timed out nor stayed unjudged reaches the pass arm (redfirstgate.go, the `RedFirstUnjudgedExit` check in `verify`). That failing row cannot occur.
   - Fix: make the exit-5 failing rows the timed-out and unjudged cases, or list 3 and 4 only.

3. MEDIUM, consistency, `_lym/plan/28-loomshed-redfirst-rules.md`.
   - The hold verdict that `verify` will return beside its result reaches `final` too. `final` calls `verify` and today turns every nil-verdict failed run, hold cases included, into `redFirstFailure` (redfirstgate.go:150-160).
   - The card lists `arrival`, `exempt` and `verify` but not `redFirstGate.final`, so that path is left without its handling.
   - Fix: add `redFirstGate.final` to the card's Edit list and state that it maps a hold to failure, as today.

4. LOW, design, `_lym/plan/03-sheddriver-wake-rule.md`.
   - `wakeRestarts` checks "count above 0" and "a counted re-step exists". Neither can be false at its one call site: the read runs only when `RepairCount > 0` (drive.go, `facts`), and `repairCount > 0` implies `lastRestepAt` found (driverules.go:271-292).
   - Fix: drop both conditions and their facts, or make them a fail-loud guard with no row.

5. LOW, design, `_lym/plan/33-shedadapters-cap-rules.md`.
   - `decideSoftCap`'s unreadable-ledger arm guards a state that upstream reads rule out. Today's comment calls it a fail-loud guard (bouncer.go, `softCapRule` doc comment).
   - The card gives it a row anyway, though `judged` and `recordedVerdict` parsed the ledger before `settle`.
   - Fix: keep it as a fail-loud wiring guard with no table row.

6. LOW, consistency, `_lym/plan/18-shedverbs-step-rules.md`.
   - The card has `stepUntilStop` call `LoopSpec.LeavesToDriver` whenever `decideChildStop` answers "check the driver's class". It never keeps the nil guard that exists today (loop.go:530).
   - Production wires the closure in `battencli/looparm.go:43` and `loomcli/looparm.go:68`, but a spec that leaves it nil would panic on that path.
   - Fix: state that a nil `LeavesToDriver` reads as not left to the driver.

Tool calls:
- One grep, for three facts not in my context: which production code sets `LeavesToDriver` (for finding 6), what `verifytree.Result.Unjudged` covers, and the values of the red-first exit codes (both for finding 2).
- I created no throwaway repository.
