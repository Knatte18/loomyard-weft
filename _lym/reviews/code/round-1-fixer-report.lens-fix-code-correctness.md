```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the fixer's change set.

**No findings.**

I traced each changed branch with a concrete input.

- **F3, `LineUndelivered`:** `Idle: probe.Idle || probe.Draft`. `IdleProbe.Draft` is only ever true when `Idle` is false, so the result is a plain union.
  - `Taken` is read first, so a working agent is never restarted by a draft.
  - A paste that landed but was never submitted now reads as idle, and the grace restarts the agent. This is what F3 asked for.
- **F6, cap line once per strand:**
  - At the cap, the first idle reading on strand-3 logs the line and records the strand.
  - A held reading clears `triageUndeliveredStrand`. The next idle reading does not log again, because `triageCapLoggedStrand` still equals strand-3.
  - After a restart the strand guid changes, so a later cap on a new strand logs once more. That is right.
- **F4, failure episode:** `stepFailed(..., "", nil)` on the success path matches `settleTriageAgent` and `postTriageHandOn`. It sits after the error return, so a failed write still logs and returns without clearing the episode.
- **F1, reset subtest** (minute 15 taken, then idle at 16, 17 and 18):
  - Minute 15 sets the restart count to 0.
  - Minute 16 is the first idle reading for strand-3.
  - Minute 17 is inside the two-minute grace.
  - Minute 18 has waited the grace and the count is below the cap, so the restart ends and stops strand-3 and the triage step starts a fourth agent.
  - That gives 4 starts and `stopped == [strand-1, strand-3]`. The earlier interrupted restart never stopped strand-2, and the fixer's gate run passed.
- **F1, taken subtest:** a `Taken && Idle` reading for ten ticks gives 1 start and no stops.
- **F1, `PromptTaken` table:** each row's expected value follows from the offset slicing.
  - The "before offset" row slices to an empty tail, so it reads untaken.
  - The offset past the end returns the error.
  - The "no prompt line" row reads taken.
- **Tests fail with the defect in place** (the fixer's red-checks, as the transcript shows):
  - Disabling the taken branch failed both dobbyengine subtests.
  - Dropping the restart-count reset failed the reset subtest.
  - Matching any instruction failed the "another instruction alone reads untaken" row.
- **Callers:** `TriageLineReading` and `LineUndelivered` keep their signatures. The one new field (`triageCapLoggedStrand`) is read only inside `restartUndeliveredTriageAgent`. `gofmt -l` was clean and the tree was clean after the restore.

Out of scope, noted only: no test pins the `Draft` branch of `runnerAgentShuttle.LineUndelivered`. F3 did not ask for one, and a missing single-case test is no finding under the test-economy rule.

No further tool calls; no throwaway repositories created.
