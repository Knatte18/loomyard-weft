---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/gatecli/closing.go#failedRunLabel
    summary: the restore-failure label says the run was not rerun, but a rerun that failed with a restore error after a first run's shortage, crash or slice-pressure stop reaches it too
    fix: "In internal/gatecli/closing.go failedRunLabel's `end.restoreError != \"\"` case, drop the clause `, so it was not rerun` from the format string, so the label reads `... not a resource shortage; way forward: ...`. Update the literal `want` of the `NuGetRestoreError` row of TestFailedRunLabel in internal/gatecli/tierrun_test.go to match. Reached by retryTier (tierrun.go:707-710) and rerunAfterFarm (farmroute.go:366-368), where retried.shortage is \"\" and crash and pressureStop stay empty when the rerun's log holds the restore error."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: design
    location: internal/gatecli/run.go#report
    summary: the restore-failure label offers `--host local` for a run that already ran on this machine, where it changes nothing
    fix: "Add a `restoreOnFarm bool` field to runEnd in internal/gatecli/run.go beside restoreError, set in report as `restoreOnFarm: record.Host != \"\"` (record.Host is empty for a run on this machine, as toolSkipLine at farmroute.go:335-338 already relies on). In internal/gatecli/closing.go failedRunLabel's restore case, append `, or pass --host local if the farm still lacks the package` only when end.restoreOnFarm is true, still built from hostFlag and beamsetting.GateHostLocal. Set `restoreOnFarm: true` on the existing NuGetRestoreError row of TestFailedRunLabel so its literal stays valid; a second row for the local wording is optional and not required by the test-economy rule."
    origin: lens:code-correctness
---

### [LOW] The restore-failure label claims no rerun on a path that reran

**Location:** internal/gatecli/closing.go#failedRunLabel
**Issue:** `report` sets `restoreError` from any failed run's log, a rerun's included. A first attempt that failed on a real shortage, crashed or hit slice pressure is rerun by `retryTier` or `rerunAfterFarm`; when that rerun fails with a NuGet restore error, `shortage`, `crash` and `pressureStop` are all empty, so the closing line says `so it was not rerun` about a run that was. The path is rare and the label is read by people only (loomshed passes the closing line through as opaque text), so the severity is LOW.

### [LOW] The `--host local` way forward is offered for a local run

**Location:** internal/gatecli/run.go#report
**Issue:** `runEnd` carries no host, so `failedRunLabel` always appends `or pass --host local if the farm still lacks the package`. For a run that ran on this machine, the flag reruns the same restore in the same place. `report` has `record.Host`, which `toolSkipLine` already uses to choose between a local and a farm way forward.

## Holistic review

- Against the record: the goal asks that NU1301 and other NuGet restore errors be read as a restore failure, reported as such without a rerun, with a NU1301 row in the classifier's tests. `failedOnShortage` gains the exclusion, both rerun routes (`retryTier` and `farmRerunCause`, plus the shortage reread in `rerunAfterFarm`) go through it, the closing label names the code, and `TestRetryTier` and `TestFarmRerunCause` each carry a NU1301 row that also holds the shortage words. Nothing beyond the goal is added.
- Focus 1: every route that reads shortage markers calls `failedOnShortage`; `budgetRerunVoid` still voids a restore-failed budget rerun through its `packageTimes == nil` case. No route reruns a NU1301 log.
- Focus 2: the codes cover NU1301 and the unresolved-package family NU1100–NU1103. Matching `error NU1xxx` case-sensitively leaves NuGet warnings out. A log holding both a restore error and a real shortage is not rerun; a restore error ends a .NET run before any test, so such a mix is not a run a rerun would clear.
- Focus 3: `restoreError` is set on passing runs too, but only `failedRunLabel` reads it, and only for `code != 0` (closing.go:42). The case order keeps the shortage, crash and pressure-stop labels ahead. The `--host local` wording is F2.
- Focus 4: the three rows sit in existing table tests on three distinct functions and assert against literals.
- Focus 5: the `Root-Cause:` trailer names the unguarded match in `failedOnShortage`, which the diff removes. The doc.go line matches the behaviour.
- Merge danger: `two-way` holds; the closing line's readers parse only its prefix, and no record format, config meaning or data changes. Blast radius `gatecli` covers what the diff can break.
- File-length ratchet: `tierrun.go` and `doc.go` change existing lines only.

## Rejected

- An ordinary test failure whose log quotes `error NU1301` gets the restore label instead of plain `(exit N)`: a contrived input, raised by no lens as a finding and not worth a change.
