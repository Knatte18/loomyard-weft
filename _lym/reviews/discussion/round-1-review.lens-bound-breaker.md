```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked each bound, guarantee and claim about existing code in the decision record; four broke.

**Claims attacked**
- D2 bound "no gate, verify-tree, git or file call, so no guard that watches its source file by name loses sight": **broken in its premise, though no move today would hit the gap.**
  - The by-name guards `verifiedtree_test.go`, `fslink/linkcalls_enforcement_test.go` and `shedverbs/seam_enforcement_test.go` (`ownProcess`) all hold.
  - `cmd/lym/daemonwakeups_test.go` scans named files for duration literals and `MS`/`Ms` constants, not for calls, so the bound does not cover it.
- D2 "no change of behaviour" with a fact struct filled by the caller, for the `shedadapters` Bouncer families: **broken.**
- D2, `sheddriver`: "each `TestGoDriver_Settle` case becomes a row of `decideDrive` or of the functions that compute its facts": **broken.**
- D2 ratchet claims (`bouncer.go` 2272, `drive.go` 1035, entries lowered or removed): held.
- D4 "the MultiLLM ordering guard the header of `planwrite_test.go` points at": held. The header points to `internal/shedadapters/multillm_test.go`.
- D4 tree-sitter link entry stays true through a kept planglyph flow: held. The guard checks the static link, which any test file importing planglyph keeps.
- D5 `TestLoopIntegration_ArmingRefusalStopsAsBootstrap` is "the one test that proves an arming refusal through a built `lym`": held. It is the only test in the only shedverbs test file that uses `lymbin`.
- D5 names and files of the kept tests (`PATTERN-run-fsm`, `PATTERN-shed-driver`, the five loop process-tree cases, the linux failed-write files): held.
- D7 "measured time later than the call's start shows the call ran the package's tests rather than a cached result": **holds in the code, but the record does not pin it.**
  - `measured` is the tier-run record's start (`internal/gatecli/report.go:330-331`).
  - A cached package gets no cost row (`internal/gatecli/counters.go:336`, `:390`).
  - A carried record holds no costs (`internal/gatecli/run.go:745`).
  - A partly carried record holds only the packages it measured (`internal/gatecli/ratchet.go:224-233`).
- D7 before figures read from `lym gate report --slug`'s `package_costs` and kept until the change description is written: **broken.**
- Constraints snapshot of the `tier1` costs: **stale.**

**Findings**

1. **MEDIUM · design · `_lym/discussion/decision-record.md` D2 and the "Review: D2" acceptance criterion.** Filling a fact struct up front changes which reads run, which seams are called and what fails, and the record states nothing that bounds this.
   - `settleUndecided` calls the `LiveRed` seam only on the auto-accept branch (`internal/shedadapters/bouncer.go:1436-1438`).
   - `escalationState` calls `LiveRed` only when a new escalation record is written (`bouncer.go:1680`, `:1701-1712`).
   - `budgetReached` calls the `Bounces` seam and logs a Warn when it fails (`bouncer.go:1625-1632`).
   - `softCapRule` reads the previous round's decision and ledger only when round ≥ 2 and the previous decision is a recorded continue (`bouncer.go:1515-1526`). Each failed read leads to its own budget escalation.
   - Effects sit between the decisions: `recordAutoAccept` runs before `acceptRound`, and `retireContinue` runs before `escalate` (`bouncer.go:1440`, `:1328`, `:1504`).
   - Counterexample: a round-1 CONTINUE outside the soft-cap window. Today it calls neither seam. With its facts filled first, it calls `LiveRed` and can log a seam failure or escalate on a read error that today's path never makes.
   - Fix: D2 states that facts are read lazily or in today's order, with each read's error carried as a fact. Or D2 excludes rules whose reads are interleaved with their decisions, and says which ones.

2. **MEDIUM · design · `_lym/discussion/decision-record.md` D2, `sheddriver` bullet.** Several `TestGoDriver_Settle` cases have no pure function to become a row of.
   - The test pins the order of seam calls, the settle records appended and what a hand-back leaves on disk (`internal/sheddriver/drive_test.go:67`).
   - Its no-group rows pin `PATTERN-shed-driver`'s rule that a nil seam group only removes rows (`drive_test.go:68`, `:263`).
   - Those branches live in `drive.go` methods outside `decideDrive`: tamper at `:562`, arbiter at `:596`, `:605` and `:693`, the arbiter-derived facts at `:753-767`, hand-over at `:814`. The call into `decideDrive` is at `:312`.
   - `driveFacts` has no field for whether a group is wired, apart from `BoardSync` (`internal/sheddriver/driverules.go:195-223`).
   - D4's one `sheddriver` loop flow does not cover the nil-group rule.
   - Fix: D2 names a home for the no-group cases and the effect assertions, a D4 flow table or a moved pure rule. Otherwise the case keeps its test.

3. **MEDIUM · design · `_lym/discussion/decision-record.md` D7 and "Notes for the plan writer".** The before cost figures stop being readable once a later call runs, and D7 never says where to keep them.
   - `package_costs.latest` under `--slug` holds only the newest row per package and tier (`internal/gatecli/report.go:330`).
   - The `tier1` card gates that the cut's own test-file cards trigger write newer rows for the same packages, so the before figures disappear from the verb.
   - D7's fallback "states its newest `tier1` row instead" then picks a row from after the change. Under `--slug` (live output) a package has no row from before the run at all.
   - Fix: D7 records each before row, with its counts and measured time, in a named place right after the before call, before any card runs.

4. **LOW · design · `_lym/discussion/decision-record.md` D2, "Bound:" sentence.** The bound covers calls, but a guard that watches a file by name can also scan literals.
   - `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` scans `internal/sheddriver/drive.go`, `internal/shedverbs/status.go`, `loopwait.go`, `loop.go` and `loopwatchdog.go` for sub-second duration literals and `MS`/`Ms` constants (`cmd/lym/daemonwakeups_test.go:40`, `:60-63`, `:131-170`).
   - A moved pure rule that keeps such a literal would leave that scan.
   - None of those four files has one today. The 100 ms `keeperMarkPoll` in `loopwait.go:634` sits in a wait, not a decision.
   - Fix: the bound also excludes duration literals, or says a move out of a file that guard lists keeps its literals in that file.

5. **LOW · consistency · `_lym/discussion/decision-record.md` D7, the measured-time sentence.** D7 states lym's behaviour without the observed result or where it is pinned, which the rubric's unpinned-tool-fact item flags.
   - Fix: cite `internal/gatecli/report.go:330-331` (`measured` is the record start) and `internal/gatecli/counters.go:336` (a cached package records no cost).

6. **LOW · consistency · `_lym/discussion/decision-record.md` Constraints table.** The `tier1` git-call figures for `shedengine` (3034) and `loomshed` (837) come from one `neve` row at 10:23.
   - That figure set is no longer current: the newer `tier2` rows, which run the `tier1` tests too, show `shedengine` at 2226 and `loomshed` at 892, measured 15:29 on septim (`lym gate report` output).
   - The table is labelled "for scale", but anyone reading it overestimates `shedengine`'s cost by about a third.
   - Fix: give the table the newer figures, or say the 3034 is superseded.

**Not checked, tool budget spent:** whether a plain `lym gate test --tier 1 <pkgs>` call, with no `--gate` key, records costs at all. `checkCosts` returns early when `!e.ratchet.on` (`internal/gatecli/ratchet.go:220`). If the ratchet is off for such a call, D7's before call records no row.

**Tool calls**
1. grep of `drive.go` for the `decideDrive` call and the nil checks on seam groups: the manifest lacked where the no-group branches are decided.
2. grep of shedverbs' `loop_arming` and `loop_unix` integration tests and `lymbin` users: needed to test D5's "the one test" claim.
3. `planwrite_test.go` header: needed to test D4's MultiLLM ordering-guard claim.
4. `ratchet.go:205-239`: needed to see which packages' costs a partly carried record holds.
5. grep for production fillers of the `LiveRed` and `Bounces` seams: one hop past `bouncer.go` for finding 1.
6. grep for sub-second literals in the watched shed wait files: needed to test the daemon-wakeups gap.

I created no throwaway repository.
