# Close rule gaps in the code-review fixer and reviewer stencils

Closes six gaps in the code-review fixer's and reviewer's stencils.
Each one let a deliberate break land, left litter behind, let a rule pass unenforced, raised a finding nobody could satisfy, or freed a checkout that a later round still needed.

## What changes

- **Red-check restore order** (`contracts/stencils/burler/burler-step-fix.md`).
  The fixer restores each break by editing the code back.
  It then reads the result of every restoring edit and of the `git diff` check, and only after that sends the commit, in a later message.
  Calls sent in one message do not stop when an earlier one fails, so a commit sent with a restore that failed committed the break.
  A temporary commit is no longer allowed as a restore point: a commit can be pushed during the session and then can't be reworded or dropped.
  The way to get a restore point is to commit the real change under its final message before breaking anything.
  The hardener's sabotage instruction (`contracts/recipes/hardener-recipe.yaml`) is the other stencil that asks for a hand-made break, and it now follows the same order.
- **Throwaway repositories for forks** (`burler-fix-self-check.md`, `burler-cluster-fan.md`).
  A read-only fork that checks how git behaves now creates its throwaway repository under `.scratch/`, at a literal path such as `.scratch/gitcheck-<lens>`.
  Before it returns, it removes that repository with `rm -rf` on the literal path, since an `rm` on a path built from a variable is refused.
  It names the repository in its report.
  Afterwards the fixer, or the review handler, removes any named repository that is still on disk.
  Both engines' edit directives now forbid a worktree, clone or checkout *of a project* under `.scratch`, and admit such a throwaway repository there.
- **Git on `_lym`** (`burler-step-fix.md`).
  A fixer may now run git commands that only read history against `_lym`, such as `git -C _lym rev-list --count HEAD`, so it has a sanctioned way to size the records branch.
  Commands that write refs, the index or files stay forbidden, `git status` included, because it may rewrite the index while the loop commits.
- **Merge-base figures** (`burler-review-format.md`, `burler-step-fix.md`).
  A review `fix` never asks for a figure that only a build of another commit gives.
  A finding that needs one is raised as class `decision`, naming the figure and the commit, so it reaches the run's parent.
  A fixer that still meets such a finding defers it and names the figure and the commit.
  It never takes the figure from whatever binary is installed.
- **Reading a state's writer** (`burler-review-format.md`).
  Before a reviewer writes a `fix` that narrows when code acts on a state, it reads every writer of that state.
  A test row the fix proposes builds only a state such a writer produces.
- **Before checkouts** (`contracts/stencils/webster/webster-body-implementer.md`, `contracts/orchrole/orch-role.md`).
  A checkout made for a run's agent, such as one of an older commit for a before measurement, now stays until the run's code review ends.
  A review fix can make the measurement stale, and redoing it needs the checkout.

## Design decisions

- Read-only git on `_lym` is allowed rather than refused by a shell guard.
  Reading history takes no lock and does not race the loop's commits.
  Refusing it would also have needed a new command to report the records branch's size.
- For merge-base figures, the review stops raising findings that need them.
  The fixer does not get a way to build another commit.
  The fixer still makes no second checkout, and the parent, who can make one, decides such a finding.
- The mechanical alternatives the issues floated are not built here:
  a command that applies a break, runs one test and restores the tree itself;
  a guard comparing the committed tree with the tree the passing check ran on;
  and a plan marking a measurement as due after review.
  The stencil rules close the reported faults on their own.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
