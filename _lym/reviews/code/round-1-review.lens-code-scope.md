```yaml
lens: code-scope
outcome: reported
```

Task: trace every change in the diff to the decision that asks for it, and every decision to the change that builds it (lens code-scope).

**Changes, each with its decision**

Decisions are named as in the second list.

1. `spentFixerSeats`, its `Run` method and the `seatengine` and `shuttleengine` imports are deleted from `finalize_queue_integration_test.go`. Traces to G1, G3 and A1.
2. `queueHub.deps` drops the `FixerSeats` default and sets `FinalizeFixAttempts = 0`. Traces to G1, G3 and A1. The zero cap ends the phase before the fixer: `failAsCulprit` takes the `rec.Spent >= FinalizeFixAttempts` branch to `endSpent` (`internal/landingshed/finalize_batch.go:595-598`).
3. `queueHub.deps` drops `Config.Fixer` and `Config.FixerTimeoutMin`. Forced by change 2: they configure only a fixer turn, and none can start.
4. The culprit phase drops the `seats` / `onRun` capture and the "fixer reached" assertion. Traces to G1 and A1, which accepts losing the hand-off to the fixer.
5. The culprit phase reads `first` from the gate record and `base` from `first^1`, and requires exactly two detached gate runs. Traces to G2 and forced by change 4: the deleted callback was the source of both values. The count check guards the `lines[1]` read.
6. The phase is renamed, and the file header, phase comment and `deps` doc comment are reworded. Forced by changes 2 and 4.
7. The sentence in the `aFailedBatchBisects` doc comment about the fake is removed. Forced by change 1.

**Decisions, each with the changes that build it**

- **G1**, drive the real seat engine, or end the phase before the fixer starts and drop the fake: changes 1, 2 and 4, by the second route.
- **G2**, the phase still holds three claims: built by change 5 and the assertions the diff keeps.
  - The leader lands nothing: `finalize_queue_bisect_test.go:94-99`.
  - The merge record names the chain base: lines 100-103.
  - The failure record names the first chain commit: lines 104-111.
- **G3**, the same fake is the default seats of the other phases: changes 1 and 2. No reference to `spentFixerSeats` remains in the directories searched (`internal`, `cmd`, `contracts`, `docs`, `pattern`).
- **A1** (Added after Discussion, 2026-12-26), a test-only change that takes the second route in both files and keeps the three claims: changes 1 to 5. The commit touches only the two test files.

**Findings**

None. No change is unrequested, and no decision is left unbuilt.

**Tool calls**

None made, and no throwaway repository created.
