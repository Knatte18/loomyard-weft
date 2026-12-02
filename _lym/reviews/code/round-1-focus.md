---
round: 1
focus:
  - "internal/gatefixer/rowstore.go, rowgate.go, await.go, record.go: the fixer's end time and verdict are written on every terminal path (reply, no reply, timeout, interruption); settle whether any path leaves a record without them or writes a verdict before the gate has judged the finished tree."
  - "internal/gatefixer/rowstore.go and internal/shedrun/kept.go, internal/lymdirs/dirs.go: records moved from the scratch directory into the kept directory's gatefix subdirectory; settle whether every reader and writer of the old location now uses the new one, whether the status commit stages the files, and whether a record written before the move is still read or fails cleanly."
  - "internal/reportengine/fixers.go and internal/reportcli/fixers.go: the per-run, per-row and window tallies (replied, no reply, timeout, interrupted, passed over, handed back, summed spawn-to-end time); settle whether the classification matches the stored verdicts and outcomes, whether records lacking an end time or verdict are tallied without error or skew, and whether the window filter and totals agree with the per-run rows."
  - "Merge danger: the record format the gate fixer writes is read by the report verb and by older or newer binaries; settle whether the change description's door and blast radius cover the format change and the new archive location."
  - "PATTERN.md, pattern/PATTERN-run-records.md, README.md, docs/overview.md, internal/*/doc.go: settle whether the docs the change touches name the tooling that wrote the change, and whether the pattern text matches the new record location and the new verb."
  - "internal/gatefixer/rowstore_test.go, rowgate_test.go, await_test.go, internal/reportengine/fixers_test.go, internal/reportcli/cli_test.go: judge against the test-economy rules whether each new test guards a break or duplicates another, and whether any existing assertion was widened or removed."
---

Seed focus for round 1, from the diff stat and commit messages of the review range.
The decision record holds only the board entry's goal: keep each fixer episode's start, end, outcome and reason, and show
fixer time, hand-backs and timeouts per run and over a period.
