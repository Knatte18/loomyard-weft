```yaml
lens: fix-code-correctness
outcome: reported
```

Checking the correctness of the code the fix changed (fix-code-correctness); no tool calls made and no throwaway repositories created.

1. **LOW** — `internal/runpusher/run.go`, `Run` with `workRemains`' new `reason` return (F9)
   - **Summary:** After a level pass, a stop condition is now reported as an unpushed push even when no commit is waiting.
   - **Evidence:** `workRemains` returns the reason before it reads `Ahead`, and `Run` then calls `noteDeclined`, which logs "leaves an owed push unpushed", and returns `declined`. Take a pusher that pushes, reads level, and then finds a refused-push record or a removed worktree: nothing is owed, yet the verb prints `declined`. This contradicts `Run`'s doc ("why it left a push unpushed, empty when it pushed until level"). The new row `AConditionFailingAfterALevelPassIsReturned` has an exhausted `ahead` queue (false), so it pins exactly this nothing-unpushed case, not the "commit made meanwhile" case of the finding.

2. **LOW** — `internal/runpusher/run.go`, `noteDeclined` and `recordFailure` (F7)
   - **Summary:** A failure that ends the pusher no longer displaces an older `Declined`, so the summary can keep naming a reason that has lifted.
   - **Evidence:** Take an owed entry with `Declined` set to the hub-pause reason. The pause lifts, a new pusher starts, and `WorktreeGone`, `Conditions` or `Ahead` fails before `markOwed` clears the reason. `recordFailure` sets only `LastFailure`, and `owedLine` reads `Declined` first, so it says "not pushed: a pause of the hub …" and counts the branch as not retried. Before the fix, the `stoppedPrefix` reason overwrote it.

3. **LOW** — `internal/runpusher/run.go`, `recordFailure`, and `internal/dobbyengine/pushsummary.go`, `owedLine`
   - **Summary:** A failure that was no push is shown as a failed push.
   - **Evidence:** A failed `Ahead` or pause read is written to `LastFailure`, and `owedLine` renders it "retried after its last push failed: <read error>", although no push was attempted. The `ledger.go` field comment was widened to cover this case, but the summary's wording was not.

The rest held when walked through: the locked re-test in `recordDeclined`, `markOwed` with `clearCheckStop`, the new `pause` signature, `pushStop` under `errors.Is`, `pusherVerbDeps` and the `-c` alternative in the amend pattern.
