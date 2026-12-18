---
round: 1
focus:
  - "internal/gatecli/farmroute.go runSkippedHere: walk every return and failure path (local slots refused, build failure, crash or timeout of the local run, the local run's own retry) and settle whether the record's skipped_rerun is nil or set exactly as the RunRecord.SkippedRerun comment in internal/gateslot/runlog.go says, and whether cost that was really spent can go unrecorded."
  - "What SkippedRerun.Tests and .Binaries are derived from (again.record.Passed + Failed, len(again.record.Launches)): settle whether these measure the tests run and test binaries started that the goal asks for, including tests that skip again here, subtests, non go-json counters, a binary that starts without yielding a launch, and several invocations or packages."
  - "Tiers that rerun whole instead of by selected name (counter cannot select tests, no targets or no {args}): settle whether their local run's cost is meant to be read from skipped_rerun, and whether docs/gate-farm.md, internal/gatecli/doc.go, farmdoc.go and the code agree on it."
  - "internal/gatecli/report.go per-call sums: settle whether skipped_rerun is counted by the same record-selection rules as the call's other figures (replaced first attempt, guard step, carried and partly carried tiers, abandoned or no-verdict records), and whether any other reader or writer of run records or report output (copying, merging, or rendering records) needs the new field."
  - "internal/gatecli/farmroute_integration_linux_test.go: the local-run fixtures now replace the first passed lines with a start event and add event times; settle whether each changed case still checks what its name says and whether the no-local-run cases still assert a nil skipped_rerun."
  - "Commit 64705aef5 brought the report help text within the Long byte cap: settle what the help text lost or gained and whether it still describes the report's fields accurately."
---

Seed focus only; no round has been judged.
The diff is three commits over eight files, against the goal of giving the local rerun's tests run and test binaries started their own fields in the run record and report.
