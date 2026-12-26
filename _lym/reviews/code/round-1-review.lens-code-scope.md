```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the goal points of the decision record (lens code-scope). The record has no `Added after Discussion` entries.

**Decisions**
- G1: the gate's help and the spawn prompt say the gate may run a fixer that commits.
- G2: the fixer's commit subject is documented where the caller reads it, or follows the card's subject.
- G3: `transfer_seconds` and `sent_dependencies` are reported per tier run, through `lym gate report` or the gate's output.
- G4: a vet tool crash is recognised, re-run once and reported with the machine's name.
- G5: a test binary's own fault in `go/types` still fails.

**Per change**
1. `weaver-template-batch.md`, new cold-fixer paragraph: G1 and G2. The lines on keeping the commits and on uncommitted fixes explain the announced behaviour, so they are not separate scope.
2. `cli.go`, new "A red --gate card call…" help line: G1 and G2.
3. `cli.go`, the two `--tier`/`--upto` lines replaced by "A manual tier runs only when --tier names it", and the `--tier` flag text extended: forced by change 2, per commit b18e2387a (help size cap).
4. `doc.go`, `# Card fixer` subject line: G2, a doc of the documented subject.
5. `farmattempt.go`, `toolchainFrames` and its comments: G4 and G5.
6. `farmattempt_test.go`, two rows: G4 and G5, one each.
7. `docs/gate-farm.md`, "or a fault of `go vet`": forced by change 5.
8. `report.go`, help, fields and `tierRunFiguresOf`: G3.
9. `doc.go`, `# Report` lines: forced by change 8.
10. `report_test.go`, fixture and expected row, with the format commit ef5581d23: forced by change 8.
11. `gateslot/runlog.go`, `TransferSec` comment: corrects the description of the figure G3 publishes, so it goes with change 8.

**Per decision**
- G1: changes 1 and 2 (3 forced).
- G2: changes 1, 2 and 4.
- G3: changes 8 to 11, in part; see the finding.
- G4: changes 5 to 7. The existing `markToolchainCrash` and `runFarm` path supplies the re-run and the machine's name.
- G5: changes 5 and 6.

No change is unrequested scope.

**Finding**
- Severity: LOW. Class: `scope`. Location: `internal/gatecli/report.go:292`.
- Summary: G3 asks for both figures per tier run, but a farm attempt that ended with no verdict gets no `tier_runs` row, so its recorded send figures are still shown by no verb.
- Evidence:
  - `runReport` does `continue` on `OutcomeNoVerdict` (`report.go:292-298`) before it appends to `tierRuns`. It does the same for abandoned records just above.
  - `runFarmAttempt` sets `TransferSec` and `SentDependencies` after the no-verdict branch too (`farmattempt.go:784-790`), and `runFarm` writes that attempt's record before the rerun.
  - So a call whose first attempt sent the dependencies and then crashed, including the vet crash of G4, shows only the rerun's figures.
  - `_lym/landing/summary.md` states this limit under `## Design decisions`, but the record does not license it. The new report help and the `doc.go` lines do not mention it.
- Fix: report the send figures of no-verdict and cancelled farm attempts too, for example as marked rows. If they stay out, say so in the report's help and `doc.go`.

Tool calls: none.
