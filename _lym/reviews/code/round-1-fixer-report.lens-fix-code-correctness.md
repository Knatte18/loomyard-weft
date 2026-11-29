```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed.

**LOW: `lymClassOf` blocked branch (`internal/sheddriver/driverules.go`), combined with `LeavesToDriver` (`internal/shedverbs/loop.go`)**

A bounded-class error at a run that is still blocked now gets no automatic retry from either side.

- **Input:** a Go-driven run, an error stop with kind `bootstrap`, transient `agent-start` or `board-claim`, and loop state `blocked`.
- **Loop:** `DriverBounded` is true, so it makes no re-step.
- **Driver:** `!stop.OK` makes `lymClassOf` return `""` before anything reads the transient, so no bounded row matches. `networkFailure` is false, and the stop reaches `!stop.OK && stop.Transient != ""`.
- **Result:** it goes to the tackler under the rule "a transient error that outlived its re-step", although no re-step was made.
- **Comment:** the new text ("takes no class from the cause") describes something narrower than the code, which also takes none from the transient.
- **Reach:** this is narrow. I did not establish that any bootstrap path on a blocked run actually raises one of the four bounded classes.

I found no other problem. These paths hold on reading:

- **Transient classes:** `Class` and `Mark` handle the marked, unmarked and nil cases. The engine re-marks with the classifier's result whenever `s.Transient` is set (`run.go`), so `fixer-fork` reaches the status over the inner `agent-start` mark.
- **Claim push:** all three `pushOwnerCommit` callers pass the new argument correctly. The transport, moved-ref, deferred and local-read-failure branches each return what their comments say.
- **New tests:** the loop, loop-spec, claim-push, F2 and fixer-spawn tests would each fail with their defect in place.

Tool calls (1 of 6):
- Read `internal/shedengine/run.go` lines 390-412 (to see whether an existing mark blocks the classifier) and grepped `internal/battencli/owner.go` for `claimStart`, which returned nothing. My context held neither.
