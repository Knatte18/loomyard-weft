---
round: 2
focus:
  - "`fetchFailure` in `internal/fabricengine/codetipsettle.go`: for each way a fetch can fail (timeout, stall, transport error, lock or I/O error, corrupt local object, silent origin), which error class, advice and pass exit code results, including for a first pass read by `firstPassExited` in `internal/dobbyengine/starts.go`, and how many remote waits does one catch-up try spend?"
  - "`Bolt.pullFetched` in `internal/fabricengine/bolt.go` and `pullBoltForCatchUp` in `internal/battencli/catchup.go`: the Bolt pull runs before the run fetch. When its fetch fails in the local repository, what does the operator read? Does every reader of the `BoltSkip` values handle each value correctly?"
  - "`TestHubCatchUp` in `internal/battencli/catchup_integration_test.go`: do its rows pin the records-store fetch failure, the `ErrFetchFailedLocally` sentinel, the fsck fallback (origin answers and every tip reads) and the `refs/remotes` half of the `unreadableTips` scan, so that breaking each one fails a row?"
  - "`unreadableTips` and its fsck fallback against real git: what happens with annotated tags under `refs/heads` or `refs/remotes`, a detached or linked-worktree HEAD, and a corrupt tree, blob or ancestor behind an intact tip?"
  - "The texts describing the new behaviour: do `_lym/landing/summary.md` (its account of how dobby treats the catch-up refusal exit, first passes included) and the doc of `CatchUpWaitFailed` in `internal/dobbyengine/catchupwait.go` (its list of causes) match the code?"
---
