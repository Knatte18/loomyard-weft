---
round: 1
focus:
  - "internal/shuttleengine/run.go, the new `setAside(spec.ResumeRunDir)` in `start`: the board entry asks only that `stopOrch` record the stop so `sweepOrphans` keeps the directory. Does the diff license this extra set-aside? Settle whether it can set aside a run directory a failed or concurrent resume still needs, and whether it runs only after the new session is up."
  - "internal/shuttleengine/stop.go, `RecordInterruptedStop` and the `recordStop` split: settle whether `FindRun` errors other than not-found are swallowed as `nil`, whether the `toldErr` guard fits a caller that only records, and whether `stopRecorded` keeps its prior behavior (record error leaves the strand untouched, removal after the record)."
  - "internal/orchcli/stop.go, `stopOrch`: the record happens under start.lock before the strand removal, and a failed record is only logged. Settle whether the failure path, the nil `recordStop` guard and `st.Strand == \"\"` are handled, and whether a recorded stopped run reaches the `runOutcomeStopped` keep in `sweepOrphans` for the orch's role on the next start."
  - "Tests: check the new tests in internal/shuttleengine/stop_test.go, run_test.go and internal/orchcli/cli_test.go, testmain_integration_test.go against the test-economy rules: tautological expectations, duplicated coverage, and an assertion changed in `completionsignal_enforcement_test.go` that may loosen a check without a `Loosened-Check:` trailer."
  - "Commit messages: the `Root-Cause:` trailer must name the defect the diff removes; the message claims the kept directory is swept after the resume, so check that claim against the `run.go` change."
  - "Docs: `internal/orchcli/doc.go`, `internal/shuttleengine/doc.go` and the `stopCmd` Long text must follow the repository's constraints document and carry no tooling names."
---

The decision record holds only the board entry under `## Goal`, with no amendments, so the entry is the measuring stick.
