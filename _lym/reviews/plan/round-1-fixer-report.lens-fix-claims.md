```yaml
lens: fix-claims
outcome: reported
```

fix-claims: checked each sentence the fix added or rewrote against the code at this worktree's HEAD.

**MEDIUM** — card 7, the added sentence "`parentMergeTip`, which takes the parent lock to read the parent's tip for Parent-Align and for the lock-free merge, runs `deps.Queue.Backstop(deps.Backstop)` right after its `guard.ensure`…"
- **Summary:** `parentMergeTip` takes the lock only on some paths, so the sentence claims more than the code does. The equal, behind, diverged and plain-ahead relations return before `guard.ensure` and run no backstop.
- **Evidence:** `internal/landingshed/parentalign.go`:
  - Line 235 reads "It holds the parent lock through guard only to read the local tip".
  - In the switch at lines 256-272, `ParentEqual`, `ParentBehind` and `ParentDiverged` return `tips.Upstream` before `guard.ensure` at line 277.
  - `ParentAhead` without `takeOwedLocal` returns the same way.
  - Only `ParentNoUpstream`, an owed-ahead parent or `PushSkipped` falls through to the lock.
- **Consequence:** the backstop runs at the lock-free tip read only when that read takes the lock. The sentence should say so, for example "when it takes the lock".
- **The new row holds:** "a lock-free merge whose tip read takes the parent lock while a move mark stands…" states that condition. A row builder still has to pick a parent relation that takes the lock, such as no upstream or owed-ahead.

**LOW** — card 8 (resume-restores-detached), the added sentence "The card needs only card 4's `RestoreDetached` and `ReadDetachState`, card 3's `BuildLandingChain` and card 7's `queueHub`"
- **Summary:** "only" is too strong.
- **Evidence:** the card also depends on card 4's `DetachState` type for its new `Deps.DetachState` field. Its `Finalize.Call` edit and its `landingDeps` edit both build on card 7's changes to those same symbols. Card 7's `Call` order is `mergeUnlocked`, `joinQueue`, `landUnderLock`.
- **What still holds:** nothing comes from cards 9 or 10, so the card can land before the leader.

The other claims I checked hold against HEAD:
- **Card 2:** `gitrepoPinnedRunBoundMethods` pins the methods whose body calls `r.run`/`r.runChecked` (gitrepoboundary_test.go:22). `-m` passes through `runChecked`, and `gitexec.Run` takes only args (gitrepo.go:83).
- **Card 3:** `commitsPastUpstream` lists a range with `git log --first-parent` (landing.go:98).
- **Card 4:** fabric runs plumbing through `gitexec.Run` in `leftovers.go` (lines 71, 75). The doc.go:141 sentence is quoted correctly.
- **Card 7:**
  - `localBranch.lacks` treats an unset upstream as lacking every commit (pusherreads.go:79-88).
  - A failed `Mode()` read halts with `LandingStopPrefix` (finalize_pr.go:266-268).
  - Under push skip, `pushParent` records no landing (finalize.go:1035-1053).
  - The `grep -rn` lists one marker line per marked test (envkit_test.go:36, 115, 167).
- **Card 9:**
  - `syncParent` fast-forwards a behind parent under the lock (finalize.go:755-766).
  - Under push skip, `pushParent` commits the records and marks the task done (finalize.go:1045-1053).
- **Card 8:** the step driver maps `ErrLockedCheckRefused` to a refusal and passes `err.Error()` through (step.go:410-412). `ErrLockedCheckRefused` text leads the wrap (run.go:599).
- **Card 10:** the k = 0 claim holds given card 9's new rule that a leader whose own link comes back Conflicted or Held builds no chain.

Tool calls:
- One `sed` of parentalign.go:228-266. My context showed only lines 265-290, and I needed the branches before `guard.ensure` to check when the lock is taken.
