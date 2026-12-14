## Goal

```markdown
PATTERN-fabric-boundary's Destruction chokepoint says every executor checks containment, ownership, dirtiness and force, with three named exceptions. destroy.go has long run ref moves and index and worktree resets outside that gate (updateLocalRef, readHeadIntoIndex, writeIndexToWorktree, checkoutClean, switchWorktree). Task tent-git-host-runs adds the host forms (moveOwnRef, resetIndexAndWorktree, removeMergeState, removeTentFile, writeDetachedHead, replaceIndex, pushOwnBranchLeased), guarded by compare-and-swap, a lease, no-follow access and confinement. The entry should say the gate binds path and branch deletions, and name the rule the ref, index and worktree primitives meet instead. The task's scope closed before this could be declared as one of its PATTERN changes.

The arbiter of run tent-git-host-runs left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Keep moveOwnRef, resetIndexAndWorktree, removeMergeState, removeTentFile, writeDetachedHead, replaceIndex and pushOwnBranchLeased in destroy.go, outside the pathRequest gate, as the base already leaves updateLocalRef, readHeadIntoIndex, writeIndexToWorktree and switchWorktree. The fixer states in each one's doc comment the guard it meets in place of the gate (compare-and-swap from the read tip, lease, no-follow access below a host-resolved directory, exclusive index lock, confined handle), and changes no pattern file.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - ungated-sentence-covers-gated-executors (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
