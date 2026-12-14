```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. Since the diff changes only `pattern/PATTERN-fabric-boundary.md` and no Go code, I checked each claim in the changed text against the code it describes.

**List: each claim, the case I ran, correct or not**

- **Claim: the gate binds path and branch deletions** (the first changed bullet, 104–107). Not correct as a scope statement.
  - Branch deletions are gated: `deleteBranch` (destroy.go:1557), `deleteRemoteBranch` (1574), and the seed's remote deletes through `checkSeedPush` (2014, 2025).
  - Worktree, link, leftover and hub deletions are gated or are one of the three exceptions: `removeGitWorktree` (1078), `removeLink` (1524), `removePath` (840), `teardownHub` (clone.go:795), and `removeWorktreeLeftover` with its three callers.
  - A ref deletion has no gate: `deleteLocalRef` (1133) deletes `refs/...held-records/&lt;slug&gt;`, which is not a branch. The new bullet's category names only moving a ref, never deleting one. The guard list does say "writes or deletes only a ref lym owns", so the category word and the guard disagree. NIT.
  - File deletions in a git dir (`removeTentFile`, `releaseIndexLock`) and the stage-directory deletions are ungated. The new bullet covers them.
- **Claim: the ref, index and worktree primitives "run outside the gate"** (line 124). Wrong as a general statement. Executors that move a ref or reset an index or worktree and do run `checkPathRequest`:
  - `updateRemoteBranch` (1602–1605)
  - `resetHardTo` (2191–2194)
  - `resetKeepUnderArchive` (2205–2208)
  - `cherryPickOnto` (2441–2442)
  - `dropTakeoverEntryAndReplayOnto` (2519–2520)
  - `resetWeftToIntegrated` (2540–2541)
  - `restoreMovePathsToHead` (2587)
  - `ResetParentToOrigin` (2252)
  - `DropLocal` (2344)
- **Claim: each ungated primitive's doc comment names its guard** (line 126). I checked every ungated primitive:
  - Correct: `moveOwnRef`, `resetIndexAndWorktree`, `removeMergeState`, `writeDetachedHead`, `pushOwnBranchLeased`, `updateLocalRef`, `deleteLocalRef`, `readHeadIntoIndex`, `writeIndexToWorktree`, `checkoutClean`, `switchWorktree`, `pruneWorktreeRegistrations`, `checkoutNewBranchFrom`.
  - Partly correct: `releaseIndexLock` names the caller-created lock. `removeTentFile` names no-follow access but not a dir the host resolved. `resetKeepOrTag` (2422) names git's refusal and the fallback tag.
  - Not correct: `removeStageIndex` (1749) names no guard.
- **Claim: each primitive meets the guard its doc names** (126 together with 136).
  - `unstageTree`'s doc says the caller holds the weft write lock (1106). Its caller `createWeftWorktreeDroppingRuns` (forkrecords.go:42) runs before the weft lock dir even exists (forkrecords.go:54) and holds no lock. Not correct.
  - `removeStageDir`'s doc says the caller holds the stage lock (1759). `makeStageDir` calls it after `AcquireWriteLock` failed (hostgit.go:170–171), so the lock is not held there. Not correct.
  - The other callers hold the named guard: `addanchor.go` takes the weft write lock, `HostGit.Close` and `SweepHostStageDirs` hold the stage lock, and the `moveOwnRef` callers pass the `own.Tip` they read.
- **Claim: the category "write or remove a git dir's file" and the guard "no-follow below a git dir the host resolved"** (124 and 133). Not correct for every writer of the same primitive. `WriteTentFile` (1687) also writes outside a git dir:
  - webster's `state.json` (websterengine/state.go:292)
  - the host correspondence index (hostmerge.go:225, through `writeTentJSON`)
- **The other guard lines:** compare-and-swap (128) is correct for `moveOwnRef`, using `UpdateRefFrom` (gitrepo/ownbranch.go:47). The lease line (129) is correct for `pushOwnBranchLeased`, the confined-handle line (135) for `resetIndexAndWorktree`, and the index-lock line (134) for `replaceIndex`, `releaseIndexLock` and `Stage` (hostgit.go `O_EXCL` open).

**Findings**

1. **MEDIUM, design.** Location: `pattern/PATTERN-fabric-boundary.md:124`.
   - Summary: "The primitives that move a ref, reset an index or a worktree … run outside the gate" reads as covering every such primitive. Many of them do run `checkPathRequest`.
   - Fix: narrow the sentence to the ungated ones, e.g. "Some primitives … run outside the gate".
   - Evidence: destroy.go:1602–1605 (`updateRemoteBranch`), 2191–2194 (`resetHardTo`), 2205–2208, 2441–2442, 2540–2541, 2587.
2. **LOW, design.** Location: `pattern/PATTERN-fabric-boundary.md:126`.
   - Summary: the claim "its doc comment names that guard" fails for `removeStageIndex`, whose doc names no guard.
   - Evidence: destroy.go:1749–1752. The reason appears only in its caller's comment, hostgit.go `copyIndex`: "A confined child writes the stage directory…".
3. **LOW, design.** Location: `pattern/PATTERN-fabric-boundary.md:126` and 136.
   - Summary: "Each such primitive meets a guard" fails for `unstageTree`. Its documented guard, the weft write lock, is not held by its caller `createWeftWorktreeDroppingRuns`, which really relies on a freshly added no-checkout worktree.
   - Evidence: destroy.go:1104–1106; forkrecords.go:28 (`NoCheckout: true`), 42 and 54.
4. **LOW, design.** Location: `pattern/PATTERN-fabric-boundary.md:136`.
   - Summary: `removeStageDir` claims the caller holds the stage lock, but `makeStageDir` calls it when taking that lock failed.
   - Evidence: destroy.go:1759; hostgit.go:170–171.
5. **LOW, design.** Location: `pattern/PATTERN-fabric-boundary.md:124` and 133.
   - Summary: the category "write or remove a git dir's file" and its no-follow-below-a-git-dir guard leave out `WriteTentFile`'s replacements outside any git dir. The new rule neither binds nor classes them.
   - Evidence: destroy.go:1685–1687; websterengine/state.go:292; hostmerge.go:225.
6. **NIT, consistency.** Location: `pattern/PATTERN-fabric-boundary.md:124` and 130.
   - Summary: the category names moving a ref but not deleting one, while the guard list covers "writes or deletes only a ref lym owns". So `deleteLocalRef`, which deletes the held-records ref, falls in neither the gate's scope nor the bullet's category.
   - Evidence: destroy.go:1131–1136; landing.go:230.

Tool calls:
- One grep for the callers of `writeTentJSON` and `ReadTreeMove`, and for `ensureWeftLockDirAt`'s use in `forkrecords.go`. The manifest had read neither the `writeTentJSON` call sites nor where the weft lock dir is set up relative to `unstageTree`.

I created no throwaway repositories.
