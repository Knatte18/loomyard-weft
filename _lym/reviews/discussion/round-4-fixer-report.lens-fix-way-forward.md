```yaml
lens: fix-way-forward
outcome: reported
```

Lens: fix-way-forward. I checked whether each refusal, way forward, row and test the fix added can be reached from the state it names and leads somewhere.

**MEDIUM — D10, the new `webster-reset` refusal for commits only on origin** ("refuses when origin's branch holds commits the own branch's tip lacks, naming them, as `moveRemoteTaskBranch` refuses today")
- A tented Master cannot carry out the way forward this refusal inherits.
- `moveRemoteTaskBranch` builds its message with `fabriccore.RemoteDivergenceWayForward` (`internal/fabriccore/resetremote.go:59-62`). That text tells the caller to run `` `git merge --strategy ours <remote>/<branch>` in the task worktree ``, then re-run the reset.
- Inside a tent that step can't run. D4's shim refuses `merge` in the code store. After D8 the real git can't write the code store's refs or objects. D10 also refuses every other reset target inside a tent.
- The text also leaves unclear whether this refusal falls under the later line "Any other refusal names the operator's `lym webster reset --to report-head` from a host shell". That operator reset hits the same `moveRemoteTaskBranch` refusal, so it doesn't help unless the operator first runs the `ours` merge from the host shell.
- Fix direction: name the way forward for the tented case explicitly. The operator runs the `ours` merge, or leaves the rewind alone if the commits may be someone else's, then re-runs the reset from a host shell. Never pass on the in-worktree `git merge` step.

**LOW — D8/D9, the prime refusal** ("a tented prime start is refused by the agent policy's `git-commondir` pin … D9's check then refuses it" and "the refusal … names the way forward, the prime's work from a host shell or with `shuttle.tenting` off")
- The way forward only exists on the D9 path, which runs on hosts without the `namespaces` layer.
- On a host with that layer, tenter refuses the start first with exit 125 for the missing `${git_dir}/commondir` (tenter README, Read-only paths, lines 676-677). That message names no host shell and no `shuttle.tenting` way forward, and the fix doesn't say who gives one there.
- The new Open risks bullet covers the decision, but not the message the operator actually sees.

**Checked, holds**
- I ran the new host-execution row for `logs/HEAD` replaced by a symlink to a marker file in a throwaway repo on git 2.53.0:
  - `git --git-dir=<common> update-ref refs/heads/task <new> <old>` moved the branch and left the marker unchanged (1 line).
  - The same update run from the linked worktree appended to the marker (2 lines).
  - So the row can be built, and it fails when the `--git-dir` rule is dropped.
- These hold as well:
  - The prime refusal's host-shell way forward in D6.
  - The `continue` refusal after `reset --hard`: its way forward is an abort, and that abort passes the `warp_start` = own-tip check.
  - The `commondir` row in the tier-1 test.
  - The two new Review criteria, whose files exist.

Throwaway repository created and removed: `/home/knatte/Code/loomyard-LYMHUB/tent-git-writes-via-broker/.scratch/gitcheck-fix-way-forward`

Tool calls:
1. grep of `RemoteDivergenceWayForward`: my context lacked the text of the way forward the `webster-reset` refusal inherits.
2. The git check (refused by the guard for an `rm` on a computed path; nothing ran): my context lacked a run of the symlinked-reflog row.
3. The git check rerun with literal paths: same reason.
4. `rm -r` of the throwaway repository: cleanup.
