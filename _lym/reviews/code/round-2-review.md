---
verdict: APPROVED
findings:
  - id: F1
    carries: F7
    severity: LOW
    class: design
    location: internal/gatecli/farmroute.go#rerunOnFarm
    summary: "When the farm refuses the budget re-run and the local re-run cannot run either (rerunOnLocalSlots returns a cause for no local slots, a refused build or a failed build), rerunOnFarm returns that cause as the re-run's void, and judgeBudget (internal/gatecli/budget.go, the void branch that sets finding.RerunVoid) still files the unconfirmed farm time as a budget finding, which the board entry forbids: never let an unconfirmed farm time stand as a budget finding."
    fix: "Ruled in scope by the parent, so build the path. Give measurement (internal/gatecli/budget.go) a bool field, such as farmUnconfirmed, and have budgetRerun set it when the rerunner's cause comes from a farm re-run that could not run on this machine either. The budgetRerunner signature returns only a result and a cause, so have rerunOnFarm open that cause with a named constant and have budgetRerun set the field when the cause opens with it. In judgeBudget's void branch, when rerun.farmUnconfirmed is set, append no finding for the package; append a notice instead, which needs a notice kind in internal/gateslot/budgetrecord.go beside BudgetNoticeRerunUnder (for example BudgetNoticeRerunVoid, with the void text) and a line for it in the budget policy's noticeLine. Add a row to fallbackCases in internal/gatecli/farmroute_integration_linux_test.go beside the refused-re-run row, where the local acquire or build also cannot run, asserting no BudgetFindings and one notice of that kind. Unverified: that the fixture rig can make the local build refuse or the local acquire fail; when it cannot, the row may need a build command that fails, which takes the failed-build path instead."
prior:
  - id: F1
    status: resolved
    answer: rerunOnLocalSlots passes acquireSlot a local buffer, so no envelope reaches stdout, and the void cause carries the envelope's error text, or the plain cause on cancellation.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
    answer: The first server offers DefaultSlots(runtime.NumCPU())+1, and cmd/lymfarm resolves a start naming no -slots to DefaultSlots(runtime.NumCPU()), so a handoff that sent the resolved count would always differ and drain, failing the second start's exit-0 assertion on any thread count.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: open
    answer: Ruled in scope by the parent and the code still files the finding on these paths; carried as F1 with class design.
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
---

### [LOW] A re-run that runs on neither machine still files the unconfirmed farm time as a budget finding

**Location:** `internal/gatecli/farmroute.go#rerunOnFarm`

**Issue:** Carries prior F7, which the parent ruled in scope.
`rerunOnFarm` returns `"it could not run on the farm: …, and " + cause` as the re-run's cause when `rerunOnLocalSlots` cannot run the re-run.
`budgetRerun` turns that cause into `measurement{void: cause}`, and `judgeBudget`'s void branch sets `finding.RerunVoid` and keeps the finding.
So the farm's first time stands as a finding no second measurement confirmed, the outcome the amended board entry rules out.
The change description says as much ("Only a re-run that can run on neither machine still leaves the first time standing"), which is the writer's claim, not a licence from the entry.

## Focus verdicts

- `rerunOnLocalSlots` and its callers.
  A failed acquire writes `output.Err`'s envelope into a local buffer, so the call's stdout gets no second JSON document;
  the void cause carries the envelope's `error` text, and a cancelled context gives the plain cause.
  A build refusal from `runBuild` carries its refusal text into the cause, and a failed build names that the build failed, which is true:
  `runBuild` appends the failure to `e.failed`, so the call fails on it.
  The build's own output goes to `e.out` as it does in `rerunAfterFarm` and `runGreenAware`; that is not this diff's change.
- The join subtest: with the first server at `DefaultSlots(runtime.NumCPU())+1`, a start naming no `-slots` that sent its resolved count would send `DefaultSlots(runtime.NumCPU())`, from `cmd/lymfarm`'s `serveOptions`, so it would drain and the subtest's exit-0 assertion would fail on any thread count. Not a defect.
- The drain on another slot count: `drainRefusal`, `docs/gate-farm.md`, `cmd/lymfarm/main.go`'s package doc and the change description each match `handOff` and `answerHandoff`.
  The package doc and `answerHandoff`'s doc say only a start whose `-slots` names another count drains, and the change description's design bullet states that a start naming none joins.
- Merge danger: `one-way` fits a field added to the frozen `farmwire.Handoff`, which lymfarm binaries of other builds read; `farm` covers what the diff can break, since the gatecli changes reach only farm-placed runs and `lym gate farm start`.

## Seen but not raised

The incremental round's rule admits only BLOCKING new findings, so these are recorded here for the parent's judgment and not as findings.

- `rerunOnLocalSlots` swallows a build refusal into a void cause, while `runBuild` has already set `e.buildDone`.
  Elsewhere a refusal halts the call through `report`; here the call goes on, and a later tier with `SharedBuild` set finds `buildDone` true and `buildFailure` empty, so it runs without the build instead of being reported blocked.
  The path needs a refusal from the build's shell start or memory-cap scope, so it is rare.
- Two hubs paired with one farm under different `gate.farm.slots` values replace each other's server on each explicit `lym gate farm start` or `pair`, and a background start in the gap after a drain can do the same, since `offersSlots` compares the farm with the calling hub's count alone.
