---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: scope
    location: internal/gatecli/report.go:292
    summary: "A farm attempt that ended with no verdict gets no tier_runs row, so its recorded transfer_seconds and sent_dependencies are still shown by no verb, and neither the help nor doc.go says so."
    fix: "In internal/gatecli/report.go, add a field NoVerdict bool with the tag `json:\"no_verdict,omitempty\"` to tierRunFigures. In runReport's branch for gateslot.OutcomeNoVerdict, before its continue, append tierRunFiguresOf(record, label, host) with NoVerdict set to true to tierRuns when record.TransferSec > 0 or record.SentDependencies is non-empty; leave every row total as it is. Say in the report's Long text, in the doc comment of runReport and in the tier_runs lines under `# Report` in internal/gatecli/doc.go that a farm attempt with no verdict that sent something has a row marked no_verdict, that a cancelled call's runs have none, and that transfer_seconds leaves out the send of a budget re-run. Keep the Long text within the 2000 bytes of maxLongBytes in cmd/lym/clitree_test.go. In TestGateReport in internal/gatecli/report_test.go, give the existing no-verdict record of call c5 a TransferSec, add no_verdict to tierRunRow, add the expected marked row after farmCardRun in the two cases that list farmCardRun, and correct the comment above tierRunRow that says a run with no verdict gives no row."
    origin: lens:code-scope
  - id: F2
    severity: NIT
    class: consistency
    location: internal/gatecli/cli.go:100
    summary: "The new help line \"A manual tier runs only when --tier names it.\" is untrue for a --gate call whose key lists a manual tier."
    fix: "Delete the line \"A manual tier runs only when --tier names it.\" from the Long text of the test command in internal/gatecli/cli.go. The --upto flag's text already says that a range leaves the manual tiers out."
    origin: lens:code-affected-set
---

The diff does what the three goal points ask, apart from the gap in F1.
The two tests it changes, `TestToolchainCrash` and `TestGateReport`, passed in a tier0 run on this tree.

### [LOW] A farm attempt with no verdict does not report what it sent

**Location:** `internal/gatecli/report.go:292`

**Issue:** The goal asks for both send figures per tier run.
`runFarmAttempt` records them for an attempt with no verdict too (`internal/gatecli/farmattempt.go:784`), and `runFarm` writes that record before the rerun.
`runReport` skips each such record before it builds a `tier_runs` row.
So when a first attempt sends the dependencies and then crashes, as in the vet crash this diff now recognises, the report shows only the rerun's figures.
The change description names this limit, but the goal does not allow it, and the help and `doc.go` do not state it.
The send of a budget re-run is left out as well: `budgetRerun` in `internal/gatecli/budget.go` copies the re-run's log, launches and failures, not its send time.

### [NIT] The help's rule for manual tiers ignores `--gate`

**Location:** `internal/gatecli/cli.go:100`

**Issue:** The replaced line spoke of manual tiers only in the `--upto` range.
The new line is a general rule, but `listedTiers` in `internal/gatecli/tiers.go` returns every tier a gate key lists, manual ones included.

## Focus answers

- **Which calls hand off.** Both the card gate and the batch gate can.
  The `fixer` setting is allowed on the `card` key alone, but `batchGateCall` in `internal/weaverengine/strand.go` renders the batch gate as a `card` call over every card of the batch.
  The prompt, the help and `doc.go` agree with the code.
- **The other claims on the fixer.** The commit subject, the separate formatting commit, the edits left uncommitted in the card's files and the reply section all match `detachfixer.go`, `fixerformat.go` and the fixer's own prompt.
  When the fixer leaves other files uncommitted, or commits the card's work, the call fails and its output gives the way forward, so the prompt need not.
- **Dropped help sentences.** The `--tier` and `--upto` flag texts still state the default, the repeat, the range and the bar on manual tiers.
  F2 covers the one line that replaced them.
- **The vet frames.** The installed Go 1.26 `vet` binary holds function names under `cmd/vendor/golang.org/x/tools/go/analysis/unitchecker`.
  The type check runs inside `unitchecker.run`, and each analyzer runs on a goroutine that function starts, so a fault in `go/types` has a matching frame.
  Code under test that imports the analysis module has frames without the `cmd/vendor/` prefix.
  The two new test rows are shortened traces with the frames that decide the case.
  No real vet crash was produced to compare with.
- **The send figures.** See F1.

## Rejected

- The help line on the fixer does not say that a `--wait` call never hands off: it says "may", and `doc.go` states the rule.
- A send that fails after the dependencies went out records the dependencies but no time: the diff does not change how the figures are recorded, and such an attempt has no verdict, which F1 covers.
- `contracts/specs/loom-plan-spec.md` does not mention the card fixer: nothing in it became false, and the goal names the help and the spawn prompt only.
