```yaml
lens: way-forward
outcome: reported
```

The plan's refusals mostly name a next step that works from the state they leave. Two do not: the record-check refusals' host-shell abort, and a leftover `index.lock` that nothing names or clears. A third gap, in Card 12's step order, lets the background pusher undo the reset on origin.

1. **BLOCKING — Card 6 and Card 8, the record-check refusals' way forward.** Both refusals send the operator to a host-shell `lym fabric merge --abort`, after which the task runs `merge-in` again. Run on the host, that is the in-process `Fabric.MergeAbort`, and it acts on the very record the host just rejected.
   - The abort refusal fires when the tent rewrote `warp_start` to an older commit. `MergeAbortRule` (`internal/fabriccore/mergeflow.go:445`) resets to `record.WarpStart`.
   - `resetMergeSides` (`internal/fabricengine/destroy.go`, the `resetHardTo` with `force: true`) runs `git reset --hard` on HEAD's branch to that commit, so the named next step rewinds the own branch to the commit the tent chose.
   - The continue refusal over a foreign `WarpSource` names the same abort, which resets to a `WarpStart` the tent may also have rewritten.
   - The way forward should not trust the record: for example, delete `fabric-merge.json` and reset in place to the own tip from a host shell, or have the host-shell abort refuse a `WarpStart` that is not HEAD's tip.

2. **MEDIUM — Card 7, `Stage`'s `index.lock` refusal names no next step.** The card refuses while `index.lock` exists and names no way forward. Card 16's sweep removes only directories under `lym-host`, never the admin dir's `index.lock`.
   - A host run killed between creating `index.lock` (`O_CREAT|O_EXCL`) and `releaseIndexLock` leaves a lock the host created.
   - From then on, every brokered stage refuses, and so does the tent's own git.
   - The refusal should name a retry, and removing a stale `index.lock` from a host shell when no git is running.

3. **MEDIUM — Card 12, the leased push runs outside the round lock.** `HostResetOwnBranch` calls `pushOwnBranchLeased` first and only then `HostGit.ResetMoving`, which takes `TryHoldPushRound`/`TryHoldRemoteRefs` just before the swap.
   - The leased push goes through `pushInRound` (`internal/gitrepo/push.go:429`), which releases the round lock when it returns.
   - In that window the background pusher can push the unchanged own branch, at its old tip, back to origin, a plain fast-forward from target.
   - The local swap then rewinds the branch below origin. Later pushes are rejected, and the run is held by a failed push that no step of this card names.
   - Taking both locks before the remote read and holding them across the push and the swap closes the window.

4. **LOW — Card 5, the way forward for a missing or unapproved host-git policy.** `HostGitRefusal` says to copy `internal/tenting/hostgitpolicy/grants.yaml` "of the running lym's source" into the config dir.
   - An operator running an installed binary has no source tree, so the named copy may have no file to copy from.
   - The card names no `lym` verb or embedded path that produces the policy.
   - Neither tenting nor dobbyengine refusal text has wording for copying a policy file to follow.

5. **LOW — Card 5, `ForHostGit`'s empty-tenter refusal has no next step.** It uses `Absence()`'s text, which names no next step, against `PATTERN-refusal-way-forward` (`internal/tenting/tenting.go:756`).
   - The broker-run path hides this behind `runBrokered`'s earlier `tenting.Look()` check (`internal/loomcli/brokerrun.go:103`).
   - `OpenHostGit`'s other callers, such as `ResetForTent` run outside the runner, get the bare text.

6. **LOW — Card 7, the gitlink refusal's way forward for `merge-stage`.** The refusal names staging the other paths by name, which does not progress when the conflicted path is itself a submodule.
   - `merge-stage` must stage exactly the conflicted paths.
   - `merge --continue` then refuses for the standing conflict, and only an abort remains.
   - The refusal should name the operator's merge from a host shell for a conflicted gitlink.

7. **LOW — Card 8, the refusal when the origin record names no parent.** It names the orch's `lym beam merge-parent` as the way forward. That verb files a new merge task. It does not repair the existing task's origin record, so the refused task cannot progress by it.

8. **LOW — Card 14, a tented `merge-in` drops its branch argument.** The argument is dropped silently and the host merges the parent branch. A writer naming another branch gets a merge it did not ask for, with no refusal.

9. **LOW — Card 16, the daemon sweep can hit a live run.** The sweep removes every directory under the hub's `lym-host` at the daemon's start. Detached `broker-run` runners outlive a daemon restart, so a live stage's copy can vanish mid-`Stage`. That run then fails with an unexplained missing file and no named next step.

Tool calls:
- One Bash call read `internal/fabricengine/spawn.go:25-45`, grepped for existing wording about copying a policy, and grepped how `UpdateRemoteBranchLeased` pushes. My context lacked whether a tented verb spawns a detached push, whether the leased push goes through the push round (it does, at `push.go:429`), and any precedent for that wording (there is none).
