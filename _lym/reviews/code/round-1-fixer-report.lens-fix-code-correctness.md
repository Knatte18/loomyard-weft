```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code in `triageagent.go`, `dobbyagents.go`, `startprompt.go` and `sendsignals.go`, and of the added test assertions.

No findings.

- **Held reading:** untaken and not idle clears only `triageUndeliveredStrand`. The count stays at 2 after the interrupted restart and the held tick at minute 6. The reading at minute 7 restarts the grace, and nothing restarts after that. That gives 3 starts with only strand-1 stopped, as the test asserts.
- **Interrupted restart:** the record is `Ended`, has no report, and the tick is before its deadline, so `concludeTriageAgent` reaches `restartUndeliveredTriageAgent`. The `Ended` branch runs before any reading, so a stopped strand cannot make the reading fail. `finishUndeliveredRestart` then writes `LineOwed`, removes the record, bumps the count and logs.
- **Why `Ended` identifies an interrupted restart:** the only writer of `Ended` is `endTriageAgent`, in `triageagent.go`. The settle and hand-on paths either have a written report or `HandOn`, or run past the deadline, so they never reach this branch. The one remaining route needs the deadline pushed back out after it passed. It then also finishes the removal, which is harmless.
- **Callers of the seam:** the signature change reaches only `dobbyagents.go` and the test wiring. Both are updated, and `go vet` and the gate passed.
- **`PromptTaken`:** `events[state.PromptOffset:]` is safe after the length check, and `PromptOffset` is `int64`, as `promptTurnStartedSince` already takes it. `promptTurnStartedSince` keeps its signature and behavior for `run.go`. `turnStartMatchedSince` delegates to the shared helper with the same checks as before.
- **Tests:** the two break checks the parent ran fail the test at the F1 assertion (5 starts) and at the F2 assertion (2 starts). The test would not pass with either defect in place.

Tool calls: none. My context already held every changed file.
Throwaway repositories created: none.
