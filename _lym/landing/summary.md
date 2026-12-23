# A repeated halt no longer posts the earlier halt's question

A run that stopped twice at the same row, with a resume in between, posted the first stop's question with the second stop's halt.
The second stop has the same stop key as the first, so `lym loom arbiter` answered it with the earlier attempt's verdict.
A parent that acted on that question repeated a settled step and resumed into the same stop.

An arbiter attempt that has been handed to the run's parent now settles no later stop.
The later stop gets a fresh arbiter within the run's spawn budget, or, when the budget is spent, a refusal.
This also holds for a manual re-run of `lym loom arbiter` after a hand-back, which can now spawn an agent.

The Go driver's notices that ask a question or say the run stopped now carry the stop's own reason,
so the parent reads what halted the run also when no agent wrote a question for it.

Design decisions:

- An attempt counts as handed over when the settle records hold a hand-back for its stop key later than its own spawn time.
  Both drivers, both arbiter wirings and a restarted driver use this rule.
- `lym loom commit-records --park` now records that hand-back for a halted run, since the llm driver writes none otherwise.
  The command records it, not the park code it shares with the Go driver, because a hand-over must leave the attempt open.
- Batten's notice hold ignores an applied attempt only once it was handed over.
  A hand-on that is not applied keeps its time after the hand-back is recorded.

To check by hand:

- An llm driver's park writes a hand-back record (`recordParkHandBack` in `internal/loomcli/commitrecords.go`).
  Check that a later stop at the same key gets a fresh arbiter.
- A real restart during a running second arbiter attempt was not tried (`resumeOpenAttempt` in `internal/sheddriver/drive.go`).
  Restart the Go driver while that arbiter runs, and check that it takes up the attempt before it steps the row again.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was not run on the current change.
  Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** sheddriver
