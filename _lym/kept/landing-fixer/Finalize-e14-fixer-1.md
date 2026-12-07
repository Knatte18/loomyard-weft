verdict: fixed

## Parent changes

## Fixes

- d5282e5bb — `internal/battencli/wire.go` stood at 1781 lines, past its file-length ratchet entry of 1778: three two-line doc comments in `readAgentActivity` and `readSessionStatesByStrand` are folded to one line each, bringing the file back to 1778 lines.
- d098c3e5e — `internal/dobbyengine/loop.go` stood at 1005 lines, past the 1000-line cap: the loop's wait between ticks (`sleep`, `awaitWake`, `nextWait`) moves unchanged into the new `internal/dobbyengine/wake.go`, leaving `loop.go` at 924 lines. `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes in tier 2.
