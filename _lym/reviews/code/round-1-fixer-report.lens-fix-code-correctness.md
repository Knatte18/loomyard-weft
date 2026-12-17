```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed by the fix (lens fix-code-correctness).

**1. MEDIUM: `internal/shedadapters/bouncer.go`, `result.Outcome == OutcomeDied || result.Outcome == OutcomeAPIError`. A rejected model on a judge that never started now reads as a transient agent start.**
- `abandonLoad` ends a rejected model in the skill-load turn as `OutcomeAPIError` with `NotStarted` set (`startup_test.go`: `result.APIError != "model_not_found" || !result.NotStarted`).
- `Runner.Run` returns that as a result with a nil error (the `RunGated` doc: "A not-ready start is returned as a result, not an error"), so it reaches the new branch.
- `judgeDiedError` then takes its `NotStarted` case and wraps `NotStartedCause()`, which is `ErrNotStarted`. `shedtransient.Class` reads that as `TransientAgentStart`, so the step loop re-steps a model that no retry mends.
- Before the fix this degraded. The review's F7 fix says "a rejected model reads as a plain death".
- This applies when the judge's run has a skill-load turn. A capped load-turn API-error hold takes the same path, and for that the transient class is reasonable.
- No test row covers a `NotStarted` api-error judge.

**2. LOW: `apierrorretry.go`, `awakeSince` with `APIErrorResend.Excluded`. After a reattach, a pause that follows the re-send can count against the bound.**
- The stored `Excluded` includes sleeps that only the old process observed. A new `Wait`'s `deadlineExcluded` does not include them.
- With 1h of sleep stored and a 30m pause after the re-send, `max(0, 30m - 1h)` is 0, so the pause counts as stalled time. That is the F4 defect, on the reattach path only.

**3. LOW: `apierrorretry.go`, the new-stall clear (`!watch.pending &amp;&amp; ... awakeSince(...) &gt;= apiErrorStallBound`). On a replay it times the error by when it is read, not when it happened.**
- Take a re-send, then `START`, then an `APIERR` one minute later while no waiter is attached, and a reattach more than 10m after the re-send.
- The replay seeds from the record, reads `START`, then clears at the second `APIERR`. The session gets another full bound and a second re-send instead of ending.
- This contradicts the `boundAPIErrorStall` comment: "ends ... once the re-sent turn fails within apiErrorStallBound of the re-send".

I found nothing else wrong in the other changed branches (F2, F3, F6, the F10 seed and clear, the `DeathCause` set, the multillm, burler and webster mappings). The parent's red-checks show the added rows failing with their code broken.

Outside this lens: verify-gate fixer, plan fixer and recovery-batch runs in `websterengine` can also end api-error. I did not check how they map it.

Tool calls:
- One `grep` of `wait.go` and `run.go` for `abandonStartup` and `Runner.Run`: my context did not show whether a not-started run returns an error or a result.

No throwaway repositories created.
