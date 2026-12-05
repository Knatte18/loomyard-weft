```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each change in the diff to the goal points of the board entry in the decision record.

**Decisions.** The record is a decision record alone. It has no `## Decisions` headings to use and no `Added after Discussion` entries.

- **G1:** a budget re-run whose farm lease is refused runs on this machine or waits for the listener. An unconfirmed farm time never stands as a budget finding. A test refuses the lease during a re-run and shows the gate reports no budget finding.
- **G2:** a start whose `gate.farm.slots` differs from the running server's count makes the server drain once its active runs end, so the next start offers the new count. Applying the count live is the alternative. A test changes the count while a server runs, and the next run sees the new count.

**Changes, each mapped to a decision:**

- **C1** traces to G1. In `internal/gatecli/farmroute.go`, `runFarm` now passes `release` to `rerunOnFarm`, which falls back to the new `rerunOnLocalSlots`. The doc comments on `runFarm` and `rerunOnFarm` change with it.
- **C2** is forced by C1: two lines of `internal/gatecli/doc.go` (562–563) describing the local fallback.
- **C3** traces to G1's test. `internal/gatecli/farmroute_integration_linux_test.go` gains the `refuseFollowUp` leaser and the `refusedRerun` row, which asserts no finding and a re-run-under notice.
- **C4** traces to G2 as the carrier of the count. It covers `farmwire.Handoff.Slots` in `messages.go`, the frozen-part rule in `farmwire/doc.go`, the field pin in `pairing_test.go`, and the `Draining` doc comment.
- **C5** traces to G2's drain:
  - `answerHandoff` drains for another named count, and `handOff` sends `opts.NamedSlots`.
  - `drain` now takes a description of the waiting server, and its log line changes with it.
  - `Options.NamedSlots` is new in `serve.go`, and `serveOptions` in `cmd/lymfarm/main.go` sets it.
  - The doc lines in `farmserve/doc.go`, `handoff.go` and `serve.go` change to match.
- **C6** traces to G2 ("so the next start offers the new count"). Without it the hub's start does nothing while a farm is connected. It covers `startFarmOverSSH` and `offersSlots` in `farmssh.go`, the `farm start` Long text, and `farmdoc.go`.
- **C7** traces to G2's test. The drain case in `TestHandoff` becomes a table with a slot-count row that asserts the second listener's farm offers 2 slots. The version row gains `-slots 1`, which C5 forces.
- **C8** is forced by C6: the `TestOffersSlots` table in `farm_test.go`.

No change lacks a decision, and no commit carries a `Pattern-Departure:` trailer.

**Decisions, with the changes that build them:**

- G1 is built by C1, C2 and C3, except for one path, in finding 1 below.
- G2 is built by C4, C5, C6, C7 and C8. It takes the drain option, not the live one, which the Goal allows. The test proves the new count through the listener's farm record, `Farms[0].Slots`, not through a run. The code-tests lens owns whether that is enough.

**Findings:**

1. **LOW, scope.** Location: `internal/gatecli/farmroute.go`, `rerunOnLocalSlots` and `rerunOnFarm`, the `cause != ""` branch.
   - **Summary:** G1's "never let an unconfirmed farm time stand" is not built on every path.
   - **Detail:** when the farm refuses the follow-up run and the local slot acquire also fails, `rerunOnFarm` returns a void cause. `checkBudget` then lets the first farm time stand as a finding with `RerunVoid`. A build failure on this machine does the same. Neither path waits for the listener, which the Goal names as the other way out.
   - **Evidence:** `farmroute.go` (diff lines 397–400 and 409–411), and `budget.go` `budgetRerun` returning `measurement{void: cause}` at line 257.
   - **Note:** this overlaps with the code-correctness lens; it is filed here only because the Goal states the rule without exceptions.

I made no tool calls and created no throwaway repositories.
