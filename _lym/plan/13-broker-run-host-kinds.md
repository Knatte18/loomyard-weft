# Card 13 — broker-run-host-kinds

**Create:**
- `plan:internal/loomcli#runBrokeredFabricMerge` -> `func runBrokeredFabricMerge(location *lymcwd.Location, step string, paths []string) strandbroker.RunResult`
- `plan:internal/loomcli#runBrokeredWebsterReset` -> `func runBrokeredWebsterReset(location *lymcwd.Location, batch int) strandbroker.RunResult`

**Edit:**
- `internal/loomcli#loomCLI.runBrokered`
- `internal/loomcli#TestBrokerRunCmd_RecordsAKindsRefusal`

**Uses:**
- `internal/loomcli#runBrokeredWebster`
- `plan:internal/strandbroker#KindFabricMerge`
- `plan:internal/strandbroker#KindWebsterReset`
- `plan:internal/strandbroker#MergeStepIn`
- `plan:internal/fabricengine#HostMergeIn`
- `plan:internal/fabricengine#HostMergeStage`
- `plan:internal/fabricengine#HostMergeContinue`
- `plan:internal/fabricengine#HostMergeAbort`
- `plan:internal/webstercli#ResetForTent`
- `plan:internal/gitexec#StopReflogs`
- `internal/loomcli/doc.go`

**After:**
- `8-fabricengine-host-merge-steps`
- `10-strandbroker-host-kinds`
- `12-webster-reset-host-run`

**Intent:**
`lym loom broker-run`, the host runner, runs D10's two gated kinds in the caller's worktree, placed as the broker placed the caller; the daemon itself touches no records store.
`runBrokered` dispatches `KindFabricMerge` to `runBrokeredFabricMerge` with the request's step and paths, and `KindWebsterReset` to `runBrokeredWebsterReset` with its batch, after the tenter check it runs for every kind.
`runBrokeredFabricMerge` calls `HostMergeIn`, `HostMergeStage`, `HostMergeContinue` or `HostMergeAbort` for the step, and answers the result as `lym fabric`'s merge envelope fields (`conflicts`, `committed`, `already_up_to_date`, `staged`) in the run's `Answer`; an error is the failed result with its text, which names its way forward.
`runBrokeredWebsterReset` answers `ResetForTent`'s envelope as the `Answer`, and its error as the failed result.
Each of the two calls `gitexec.StopReflogs` before its first git and defers the restore, so the code store's, the worktree's and the records store's git all write no new reflog.
Each of the two logs one line through `logger.Info` naming the starter (`request.Starter`), the kind, the step or batch, and the outcome, so the host's log names each operation served.
The runner writes it in place of the daemon, which only spawns the detached runner and never learns the outcome (the decision record's added entry "The host runner logs each operation").

`TestBrokerRunCmd_RecordsAKindsRefusal`, tier1, gains two rows on its pair fixture with the stand-in tenter:
a `fabric-merge` `merge-in` request records a failed result naming the host-git policy's copy and approval, since the fixture has none,
and a `webster-reset` request on the pair, with its worktree's HEAD switched to another branch, records the refusal naming `git switch`, which `ResetForTent` gives before it opens the host git.
It adds nothing to a tier0 run.

**ImpactSummary:** Two new arms in the runner's kind switch; the existing kinds and relaunches dispatch as before.

**Commit:** 13: Run the fabric-merge and webster-reset kinds in the host runner
