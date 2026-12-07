```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the F1/F2/F3 change set. I found one LOW case.

**LOW: the "recorded episode" branch in `arbiterHoldsChildStop` (`internal/beamcli/dobbyrunwatch.go`, `if episodeState != status.State`)**

- **Summary:** a record for the same state can belong to an earlier stop, and the run watch then times the new stop from that stop's start.
- **Case:** batten's record holds `{awaiting, since: T0}`. The child resumes and halts as `awaiting` again at T1 before any batten pass records `running`. `StopEpisode` returns T0 because the state matches.
- **Effect:** if T1 is past T0 + timeout + `noticeReportWait` and the new stop key has no attempt yet, `StopHold` returns not held. The run watch then tells a stop the arbiter is about to take. The file-mtime reading before the fix held it.
- **Bounds:** batten's own notice behaves the same way, since `observeState` does not move `since` for the same state (`internal/battenshed/notice.go:213-215`). It needs batten to miss the whole running interval between the two stops. The review's fix asked for exactly this rule.

I checked these and found no defect:

- **`StopEpisode`:** a missing record returns an empty state, so the reader falls back to the mtime with a zero `offSeen`. A read or decode error reaches `arbiterHoldsStop`, which warns and tells the stop.
- **F2 guard:** a `Halted` run with a running batten is still asked about. `Paused`, `Cancelling`, `Cancelled` and a non-running batten are told.
- **Callers:** no existing signature changed.
- **Tests failing with the defect in place:**
  - The fixer's red checks showed both new `TestRunWatch` rows and the park-marker and rewrite rows failing.
  - By reading the code, `AnEpisodeOfAnotherStateIsNotRead` would fail if the state comparison were dropped; it was not run broken.

I created no throwaway repository.

Tool calls:
- Read `internal/runfsm/state.go` and grepped `internal/battenshed/innerrun.go`: my context lacked the state precedence and how batten treats a halted child.
