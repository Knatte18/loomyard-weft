```yaml
lens: fix-affected-set
outcome: reported
```

Fork report, fix-affected-set lens: I checked that the fix covers every member of each finding's set.

**Unchecked findings:** none. F24, F25 and F27 were rerun against the plan and the code. F26, F28 and F29 were checked from context.

**Findings**

1. **LOW.** Card 3, "The leased push under held locks" (F25).
   - **Stale comments:** the new method is a force-shaped push that transfers under the remote-refs lock and outside the push round. The card updates only `HoldRemoteRefs`'s doc comment.
   - **Sites the card makes false:**
     - `internal/gitrepo/push.go`: the header says every push goes out in the push round and transfers outside the remote-refs lock.
     - `internal/gitrepo/push.go`: `UpdateRemoteBranchLeased`'s doc says "It is the package's only force-shaped push".
     - `internal/gitrepo/remoterefslock.go`: the header says a push's transfer runs outside the lock.
     - `internal/gitrepo/doc.go`: says push methods transfer outside the lock, and that a leased update goes in the push round.
   - **Card gap:** its `doc.go` paragraph covers only the handles and the plumbing writes.

2. **LOW.** Cards 2 and 13, the "No reflog" text (F24).
   - **What is covered:** `StopReflogs` is called only in the `fabric-merge` and `webster-reset` arms.
   - **What is not:** the added decision says "Every host git run for a tented session". The existing `webster` kind (`RunAndSync`, which commits records) and the loom kinds in `internal/loomcli/brokerrun.go` also run host git for a tented session, and still append reflogs.
   - **Judgement needed:** the review's fix named only the two new kinds. Whether the decision reaches the older kinds is a reading the fixer should at least record.

3. **LOW.** Card 7, the `TestHostGit` row "with `gitexec.StopReflogs` in force … `Commit` creates none".
   - It pins `gitexec`'s behaviour from a `fabricengine` test, which card 2's `TestStopReflogs_LaterGitWritesNoReflog` already pins in its own package.
   - This is the same `PATTERN-fabric-core` set as F29. The review's fix proposed the row.

**Checked and covered**
- **Code-store ref updates in host mode:** `Commit`, `ResetMoving`, the fast-forward start, the merge-in fetch, the reset's fetch and the leased push all have the link check.
- **Merge flow's upstream sync:** its fetch and `ActionUpstreamFastForward` run only when `intoTarget` is set (`internal/fabriccore/mergeflow.go:237-252`), which no host merge step sets.
- **Unconfined fetches with the admin dir as git dir (F27):** `internal/webstercli/reset.go` shows no other member on the `report-head` path that the cards leave in place.

**Extra tool calls** (no throwaway repositories created)
1. Grep of `internal/webstercli/reset.go` for git-touching calls: the reset flow was not in context.
2. Grep for `wrapMergeSyncError` and sync action names: the merge flow's sync step was not in context.
3. Read of the `wrapMergeSyncError` call sites: needed to identify the failing action.
4. Grep of `mergeflow.go` and `merge.go` for the upstream fast-forward: needed to see which rule emits it.
5. Read of `fetchForSync`, `runUpstreamFastForward` and the rule lines: needed to see what they write.
6. Grep for `intoTarget`: needed to see when the sync runs.
