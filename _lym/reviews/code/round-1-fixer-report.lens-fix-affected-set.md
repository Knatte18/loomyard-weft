```yaml
lens: fix-affected-set
outcome: reported
```

**Task:** fix-affected-set check of the set-shaped premises behind F1–F6.

**Findings left unchecked:** none.

**Findings**

1. **MEDIUM: `_lym/landing/summary.md`, `**Blast radius:** batten`.**
   F2 changed what `Bolt.Pull` and `PullThenCommitWritten` return for every caller, so the line now understates the reach.
   - A local fetch failure used to be `fetch_failed`, which becomes `ErrOwnerOriginUnreachable`, and callers degraded to the local board.
   - It is now a hard error in `pairteardown/runread.go:81`, `tendercli/runintents.go:162,198`, `battencli/cancel.go` (`PullBolt`) and the owner and registry writes in `boardengine`.
   - The new skip also reaches `loomcli/landingdeps.go:180`, `beamcli/dobbydeps.go:945`, `fabricengine/hubpull.go:54` and `machinecli`.
   - The review's rejection of the blast-radius point rested on "the changed fabric functions have only battencli callers", which F2 ends.
   - The summary's new bullet mentions "board writes", but the Blast radius line does not.

2. **MEDIUM: the "other than on its transport" wording.**
   It appears in the `FetchPairTips`, `FetchRecords` and `fetchFailure` docs, the `BoltSkipFetchFailed` comment and the summary.
   - `gitrepo.Repo.Fetch` returns a plain error for a non-zero exit (`internal/gitrepo/pull.go`, "git exited %d"), so `IsTransportFailure` only matches the timeout or stall `*GitError`.
   - A fetch that exits on a connection reset or HTTP 503, followed by an `ls-remote` that answers, is still classed `ErrFetchFailedLocally`. The comments say it is returned as it is.
   - Since F2 this also covers board writes and the readers in finding 1, which refuse where they used to fall back to the local board.

3. **LOW: `bolt.go` `pullFetched`, `b.skip(BoltSkipFetchFailedLocally, fetchErr.Error())`.**
   `BoltWriteResult` says "SkipDetail names the way forward" (`fabriclayout/verbresults.go`). The `fetchFailure` branch "the local refs could not be read: %v" names none.

**Checked and covered**
- **`BoltSkip` value switches:** the three `boardengine` files and `pullBoltForCatchUp` send the new value to their default branch, which carries the detail. The other pull callers treat any non-empty skip generically.
- **F3 and F4 test paths:** records branch tip, tracking ref, fsck fallback and the sentinel each have a row or assertion.
- **F6:** I found no other list of `CatchUpWaitFailed` causes left stale.
- **Note, not a finding:** no test names `BoltSkipFetchFailedLocally` or F1's early return.

**Tool calls**
1. Grep for failed-fetch and `BoltSkip` wording: my context held only the symbol search, not the prose sites.
2. Grep for the catch-up failure cause lists (F5, F6): not previously searched.
3. Read the `tendercli`, `fabriccli` and `adoptcli` pull sites and grep all Bolt pull callers: those bodies were not in context.
4. Read the `beamcli`, `hubpull` and `loomcli` pull sites: not in context.
