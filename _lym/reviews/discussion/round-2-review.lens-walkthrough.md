```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's purpose.

**List (decision, case, result)**
- **D1**, `sheddriver` cut "mainly by folding": broken. See finding 1, since the wake-stamp rule is not in a pure function.
- **D2, Bouncer hard-cap retire path:** held. `settleUnconverged` reads the decision, then `atHardCap` (which reads the grant file), then `retireContinue` moves the record aside, then `escalateRecording` runs `readEscalation` (record now absent), then `OnHalt`, then `state()` (which calls `LiveRed`), then the write. D2's staging text keeps this order.
- **D2, Bouncer auto-accept branch in `settleUndecided`:** held. `budgetReached` short-circuits `atHardCap`, then `readEscalation`, then the blocking ledger read (only when the window is open), then `liveRedDetail` (only on the auto-accept condition), then `recordAutoAccept`, then `acceptRound`. The general rule that a read keeps its branch covers all of these.
- **D2/D4 `loomshed` red-first, case "code beside prose still runs the check and holds":** held. As a `tier0` row over the changed-paths fact and a `verifytree.Result` it needs no git. The tier1 hold and held-tree final still run the real `ChangedPaths` read.
- **D2/D4 `sheddriver`, cases "a wake stamp eleven minutes past the last re-step restarts the count" and "a failing successor spawn leaves the report and park marker":** broken (finding 1).
- **D3, `sheddriver` rig shared by drive, stop-identity, settle and landing-rerun tests:** held.
- **D4 `sheddriver` nil-`CommitRecords` row ("no commit seam: a done run exits with no commit"):** held.
- **D5, deletion of a covered narrow test:** held, but it inherits finding 1's gap for the loop cases.
- **D6, `shedadapters` and `sheddriver` (tier1 tests are `circling_linux_test.go` and `tacklerrecords_linux_test.go`, both kept by D5):** held. Before and after rows both exist.
- **D7, before row copied by an early card into the "change description", read by the reviewer at the end:** broken (finding 2).
- **D8, a comment naming a deleted test:** held.

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md:70-71` (D2's `sheddriver` bullet, changed by the F3 fix), together with D4's `sheddriver` bullet at :112-115.**
   - **Summary:** D2 sends the wake-stamp cases of `TestGoDriver_Settle` to rows of "the functions that compute its facts, such as the repair count and the last re-step". But the wake restart rule lives inline in `drive.go`, so no existing pure function decides it. D4's flow table covers only a re-step, a tackler call, an arbiter call and a hand-back. That leaves the wake restart and the loop cases with no row and no flow, against the entry's "no rule left untested".
   - **Wake rule location:** the threshold rule (stamp minus last re-step ≥ `wakeRestartGap` restarts the count, only when `RepairCount > 0`, and an unreadable stamp leaves the count) is inline in `internal/sheddriver/drive.go:782-786` around the `CompletedWake` seam call. `lastRestepAt` (`internal/sheddriver/driverules.go:283`) only finds the time, so a row of it cannot hold the eleven-minute versus five-minute cases.
   - **Other loop cases with no home:** the hand-over notice → lock release → spawn order, the park marker left after a failed spawn, the network wait record, the pause hold, and the goto made during a wait (`internal/sheddriver/drive_test.go` cases at 375-443, 745-768). `decideDrive` does not decide any of them.
   - **Fix direction:** D2 either moves the wake-restart decision into a pure function in `driverules.go` with rows, or D4's `sheddriver` flow table names the loop shapes it holds (wake restart, wait record, hand-over order and failed spawn, pause hold).

2. **BLOCKING, design, `_lym/discussion/decision-record.md:167-169` (D7's copy step, added by the F5 fix), with the Notes bullet at :248-249.**
   - **Summary:** the card right after the before call is told to copy each package's before row "into the change description's figures". The change description is `_lym/landing/summary.md`, and the spec says the `Describe` row, the run's last content-producing step, writes it. So there is no change description when that card runs. A card that writes the file early has it rewritten by `Describe`, which is told nothing about the before figures.
   - **Why the figures are then lost:** `package_costs` keeps only the newest row per package and tier (`internal/gatecli/report.go:328-332`). After the run's own later calls, neither the copy nor the fallback can recover the before figures.
   - **Evidence:** `_bolt/_lym/specs/loom/loom-final-summary-spec.md:11-13` ("That step is the `Describe` row … It writes `_lym/landing/summary.md`"); `_bolt/_lym/stencils/loom/loom-rubric-code-review.md:31`.
   - **Fix direction:** name a tracked file the before rows are written to, which the `Describe` writer reads, and have D7's criterion check that the figures came from it.

**Tool calls**
- grep of `CompletedWake` and wake in `internal/sheddriver` production files: to find where the wake-stamp rule sits, which the manifest lacked.
- grep for tier1 `tiergate.Require` in `shedadapters` and `sheddriver`, and for "change description" in the loom specs and stencils: for D6's after rows and D7's destination.
- read of `loom-final-summary-spec.md` lines 1-34 and grep of `summary.md` in the loom stencils: to learn who writes the change description and when.

I created no throwaway repositories.
