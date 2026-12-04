---
round: 1
focus:
  - "internal/gatecli/tierrun.go `failedOnShortage` and the farm rerun path (`farmroute`): does every route that reads shortage markers (local retry and farm rerun) go through the restore-error exclusion, or can one still rerun a NU1301 log?"
  - "internal/gatecli/restoreerror.go `nugetRestoreErrors`: does the code list cover the restore errors the record names (NU1301 and other NuGet restore errors), and does matching `error NU1xxx` as a substring risk a false match on a log that also holds a real shortage or test failure?"
  - "internal/gatecli/run.go `report` and closing.go `failedRunLabel`: is `restoreError` set only for a failed run, and does its case order in `failedRunLabel` keep shortage, crash and pressure-stop labels correct when a log holds both a restore error and another marker? Is the `--host local` way forward valid for every route that reaches this label?"
  - "Tests against the record's ask (a NU1301 row in the classifier's tests): are the three new test rows non-redundant under the test-economy rule, and does each assert from a literal rather than the code's own helper?"
  - "Commit message `Root-Cause:` trailer and claims: does the named defect match what the diff removes, and does the doc comment change in doc.go match the behaviour?"
---

The diff is confined to `internal/gatecli`.
The merge danger is low: no record format, config meaning or data deletion changes.
