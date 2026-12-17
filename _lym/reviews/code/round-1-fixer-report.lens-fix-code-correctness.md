```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F1 and F2.

no findings

What I traced:
- **F1, run finishes mid-read:** this covers finishing before `RunLanding`'s status read, and between that read and its lock probes. `RunLanding` answers false, the second `RunPastFinalize` answers true, and the run is skipped. A newer tip carrying its commit may then be pushed in the same pass, which is how a run already past Finalize was treated before the fix.
- **F1, halted or dead-driver run:** both `RunPastFinalize` reads answer false, so the refusal is still recorded.
- **F1, second read fails:** the error propagates, as it does for the first read.
- **F1, nil return when the run is skipped:** `run.go` clears `PushNow` at the start of a pass (by the grep line, not a full read), so a record written mid-pass should still be served.
- **F1 test:** `prepareParent` reads `finished == false`, so the new row reaches the second read. It failed with the re-read's `continue` removed.
- **F2 test:** every row matches the seam. The run-lock, blocked, no-scratch-directory and driver-lock rows each failed under a matching break. The both-locks-free row is the negative case and was not broken separately.

Tool calls:
- One grep of `internal/runpusher/run.go` for `PushNow` and `settleParent`: my context did not show how the pusher loop treats a landing recorded during a pass.
