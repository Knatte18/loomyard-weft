```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set against its surroundings.

1. **MEDIUM: `_lym/landing/summary.md`, `**Blast radius:** batten` (left unchanged).**
   - The line no longer matches the change: F2 changes the Bolt pull every board writer goes through.
   - The same file's new bullet says "the catch-up and board writes no longer report an unreachable origin for it".
   - Readers of the new skip: `internal/boardengine/board.go:311`, `ownerset.go:55` and `:180`, and `registrysetter.go:182` send `fetch_failed_locally` to their `default` refusal instead of `ErrOwnerOriginUnreachable`.
   - Through `PullBolt`, `pairteardown/runread.go` (`ReadRunPulled`) and `battencli/cancel.go` (`endOnly`) now refuse where they used to fall back to the local board. `adoptcli` and the runpusher parent refresh use the same function.
   - The review's reason for accepting "batten" was that "the changed fabric functions have only battencli callers". F2 made that false.
   - The title and the intro also describe only the run's catch-up fetch, but the new bullet covers the rest.

2. **LOW: `internal/battencli/catchup_integration_test.go`, the `t.Setenv` comment in the `localFetchFailures` loop.**
   - It says "The Bolt checkout shares the records store, so its pull would meet the same corrupt object first."
   - That holds for the two records rows only. The third row corrupts nothing: it holds a lock on a tracking ref in the code worktree.
   - The table's comment "corrupt breaks the pair's repository" is still true.

3. **LOW: `internal/fabricengine/codetipsettle.go`, file header (unchanged).**
   - The header says the file holds "the owner's side of a code tip origin lacks" and "fetches a pair's tips or a worktree's records".
   - `ErrFetchFailedLocally` and `fetchFailure` in this file now also class the Bolt pull's fetch (`bolt.go`, `fetchForPull`), which a reader of the header would not expect to find there.

I found no other disagreement in the doc comments of `PullBolt`, `ReadRunPulled`, `HubCatchUp`, `pullBoltForCatchUp`, `BoltWriteResult` or `CatchUpWaitFailed`. A grep found no doc listing the skip values.

Outside my lens: the Bolt push replay's own fetch (`pushclassified.go`, `retryBoltPush`) does not go through `fetchFailure`. The fix did not touch it or make it worse.

Tool calls:
- grep for `.Fetch()` and replay fetch sites in `internal/fabricengine`: my context held only `bolt.go` and `codetipsettle.go`, not the other fetch sites.
- grep for fetch-failure prose in package docs and `boardengine`: my context lacked those files' doc comments.
