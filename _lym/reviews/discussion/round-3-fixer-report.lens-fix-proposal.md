```yaml
lens: fix-proposal
outcome: reported
```

**fix-proposal lens: findings on the review proposals the fixer carried out as proposed**

**1. BLOCKING: webster-reset now trusts a HEAD read the tent can flip (F1, items 3 and 4)**
- **Changed text:** the decision-record.md D10 `webster-reset` paragraph ("The host refuses unless HEAD is a symbolic ref to the own branch when it plans the reset. `PlanReset` already refuses … so every head it admits is an ancestor of the own tip") and the new Bound ("any ancestor of its own branch's tip … no gated run moves another branch").
- **What is wrong:** the fix removed the explicit host check "a target that is neither an ancestor of the own branch's tip nor in its trusted reflog (D6)". It now relies on `PlanReset`, which reads HEAD again through `geom.git().HeadSHA(geom.WorktreeRoot)` (internal/websterengine/reset.go:215-224).
- **Case:**
  1. The host sees HEAD as a symbolic ref to the own branch.
  2. The tent then points HEAD at `refs/heads/<other task>`.
  3. The tent-written report names commit X, which is on that other branch only.
  4. `PlanReset` finds X to be an ancestor of HEAD and admits it.
  5. The compare-and-swap from the own tip to X succeeds, because it checks only the old value, not ancestry.
  6. The leased push puts X on origin's own branch too.
- **Effect:** the own branch is set to another task's history. The Bound "any ancestor of its own branch's tip" is false.
- **Fix:** keep the ancestor check against the own branch's tip, read by its ref name rather than through HEAD, as its own refusal.

**2. MEDIUM: a fast-forward `merge-in` moves the ref before the worktree can follow (F1(1)/F4 plumbing route)**
- **Changed text:** D10 "`merge-in`: when the source descends from the own tip, the own branch moves to the source by compare-and-swap, and the index and the worktree follow."
- **Case:**
  1. A file the merge changes also has an uncommitted edit in the worktree.
  2. The compare-and-swap moves the own branch to the source.
  3. The confined `read-tree -m -u` then refuses to overwrite the dirty path.
  4. The branch is now at the source while the index and worktree are still at the old tip. HEAD follows the branch, so `git status` shows the merge reversed as staged changes.
  5. The agent's next brokered `git commit -a` commits that reversal and silently undoes the merge.
- **Contrast:** porcelain `git merge --ff` checks the worktree before it moves the ref. The record states no order and no rollback for a failed index or worktree update.
- **Fix:** update the index and worktree first, then move the ref; or roll the ref back by compare-and-swap when the update fails.

**3. LOW: the new PATTERN rule text drops existing content (F10)**
- **Changed text:** the `PATTERN-gitrepo-client-boundary — changes:` bullet.
- **What is wrong:**
  - It drops "`gitrepo`/`dotgit` do", which said who parses git output.
  - It shortens "under tenter freeze while a `git_check` start is registered" to "frozen under a `git_check` start". That reads as if only git inside such a start is frozen, when the rule freezes host git while such a start is registered.
- **Evidence:** PATTERN.md:32, the current entry line.
- **Fix:** restore the meaning by cutting elsewhere, for example "via `gitexec`/`gitrepo`" → "via gitexec/gitrepo".

**Proposals checked with no finding:**
- **Master-only admission (F1(2)):** only Master's instructions run the report-head reset (contracts/stencils/webster/webster-template-master.md:197), so restricting admission to Master blocks no legitimate caller.
- **Also no finding:** F2's routing by code store, F5's exclusive `index.lock`, F6's config directory under lym's state directory, F7's removal of merge state, F8's criterion and F9's placement in fabricengine.

Throwaway repositories created: none.

Tool calls:
- One grep of contracts/internal for `reset --to report-head`, to learn which roles run the report-head reset. My context did not show the webster stencils.
