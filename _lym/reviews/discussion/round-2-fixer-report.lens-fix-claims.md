```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked whether the claims the fix added hold against the code at HEAD. Most do; two do not.

1. **MEDIUM.** D10's new rule contradicts D10's own routing of the merge verbs.
   - **Changed text:** "Every `lym fabric` verb that writes the code store, under `internal/fabriccli/`, refuses inside a tent when the common dir of the repository it acts on is `LYM_CODE_STORE`, whatever the role".
   - **Problem:** taken literally, this also refuses the merge-task writer's `merge-in`, `merge-stage`, `merge --continue` and `merge --abort`. Those verbs act on the code store, yet the first bullet of the same decision routes them to the host as `fabric-merge`.
   - **Evidence:** the sentence the fix replaced read "Every other `lym fabric` verb …". The fix dropped "other", so nothing exempts the routed merge verbs any more.

2. **LOW.** D7 claims "Once both are taken, no push of the code store transfers", which is too strong.
   - **Problem:** the round lock only holds back pushes that go through `gitrepo`'s push round. It does not stop a push made outside `gitrepo`, such as a plain `git push` from an operator's host shell.
   - **Evidence:** `internal/gitrepo/doc.go:71-76` says the round covers `Push`, `PushBranch`, `PushCommit`, `PushRebaseFree`, tag pushes, deletes and leased updates. A push from outside the round is checked only by the `ListRemote` read just before the swap, not blocked during it.
   - **Fix:** scope the sentence to "no push lym makes through `gitrepo`".

The other claims hold:
- **Merge record:** the keys `warp_start` and `warp_source` exist (`internal/fabriccore/merge.go:36,38`).
- **Merge abort:** a fast-forwarded merge-in deletes its record in the same run (`finishAnswer`). `ConcludeMayHaveLanded` refuses an abort once the head has left its start.
- **Push round lock:** it is internal to `pushround.go` and held for the whole round (`pushround.go:150-155`). `ListRemote` reads origin through `git ls-remote` and writes no ref (`remotelisting.go:55-58`).
- **Parent-tip fetch:** `ReadParentTips` fetches only when the caller asks. `beamParentTips` asks only when an upstream exists and push skip is unset (`internal/beamcli/deps.go:207-214`), which matches "as it does today when the hub's push skip is set". Both `ParentUnmerged` (beam ready) and `ParentConflicts` (merge-parent) go through it (`deps.go:483-505`). `f.code.MergeTree` is at `parenttips.go:327`.
- **Orch launch:** the orch starts through `Runner.Start` (`orchcli/start.go:201`), and the launch path goes through `launchWithTenter` (`shuttleengine/tenter.go:461,488`).
- **Hardener sandbox:** the root is `.lym/harden-sandbox` (`roleguard.go:91`, `lymdirs` `HardenSandboxDirName`).

I created no throwaway repositories.

Tool calls:
- parenttips.go lines 25-60, merge record JSON tags, and the sandbox root name: my context did not have the fetch condition or the JSON key names.
- `beamcli/deps.go` fetch condition, `ListRemote`'s doc, and `pushround.go`'s lock span: needed for the push-skip claim and the lock claim.
- `orchcli/start.go` and the `launchWithTenter` call sites: needed for the support log's claim that the orch starts tented.
- `beamcli/deps.go` lines 170-196 and 478-512: needed to confirm that merge-parent's `ParentConflicts` goes through the fetch.
