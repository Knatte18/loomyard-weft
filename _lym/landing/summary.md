# Stencils close red-check, scratch-repo, _lym git, baseline gaps

Closes the rule gaps in the code-review fixer's and reviewer's stencils that let a deliberate break land,
leave litter, raise findings no one can satisfy, and free a checkout a later fix still needs.
Only instruction text changes, plus one comment in `internal/burlerengine/doc.go`; no code path changes.

Closes #334
Closes #335
Closes #346
Closes #352
Closes #351
Closes #350
Closes #359
Closes #327

## What changes

- **Red-check restore (`burler-step-fix.md`, `hardener-recipe.yaml`).**
  A fixer restores each deliberate break by editing the code back, reads the result of every restoring edit and of the `git diff` check,
  and sends the commit in a later message.
  Calls sent in one message run even when an earlier one fails, so a commit beside a failed restore used to commit the break.
  A temporary commit as a restore point is forbidden, since lym may push it and a pushed commit is neither reworded nor dropped;
  the fixer commits the real change under its final message before breaking anything.
  The hardener recipe's sabotage step carries the same two rules.
- **Throwaway repositories (`burler-fix-self-check.md`, `burler-cluster-fan.md`, both `edit-directive.md` files, `internal/burlerengine/doc.go`).**
  A fork makes its throwaway repository at `.scratch/gitcheck-<lens>`, or `.scratch/gitcheck-<lens>-<n>` for a second one, and removes it with `rm -r` on its literal path before it returns.
  The edit directive no longer forbids this: it forbids a worktree, clone or checkout of a project under `.scratch`, and says a throwaway repository holding no project may live there.
  The fixer, or the cluster-fan handler, removes any repository a fork's report names that is still on disk.
  For a fork that returned no report it lists `.scratch` and removes each `gitcheck-<lens>` entry.
  That removal is named as an exception to the write-surface rule beside the lens reports.
- **Git on `_lym` (`burler-step-fix.md`).**
  The rule "never run any git command against a `_lym` path" becomes: never push, and against `_lym` run only git that reads history,
  such as `git -C _lym log`, `show` or `rev-list --count HEAD`.
  A command that writes refs, index or files is forbidden, `git status` included, since it may rewrite the index while the loop commits.
  This settles the question the old rule left open: sizing the records branch is now allowed.
  The shell guard is unchanged, so the rule is still enforced by instruction text alone.
- **Merge-base figures (`burler-review-format.md`, `burler-step-fix.md`).**
  A reviewer's `fix` never asks for a figure that only a build of another commit gives, such as a measurement at the merge base.
  It raises a `decision` finding that names the figure, the commit and why the target needs it.
  A fixer that meets such a finding defers it, naming the figure and the commit, since it makes no second checkout
  and an installed binary is no build of a known commit.
- **Before checkout (`orch-role.md`, `webster-body-implementer.md`).**
  A checkout the orch makes for a run's agent, such as an older commit for a before measurement, stays until the run's code-review loop ends.
  The implementer never reports it as done with and never asks for its removal,
  because a review fix to the measured code makes the measurement stale and its redo needs the checkout.
- **Narrowing findings (`burler-review-format.md`).**
  Before a reviewer writes a `fix` that narrows when code acts on a state, such as a hook keyed on a field of a record,
  it reads every writer of that state, and a proposed test row builds only states such a writer produces.

## Design decisions

- Stencil text only, with no mechanical guard.
  Issue #334's idea of a red-check verb, and #351's idea of refusing `git -C _lym` in the shell guard, are not built;
  the rules are prompt text.
  A test that pinned the wording would pin human-read text, so none was added.
- Read-only git on `_lym` is allowed rather than refused with a new verb, because the one need seen, sizing the records branch, is met by `rev-list --count`.
- A merge-base figure is routed to a `decision` finding and a deferral rather than a sanctioned second checkout.
  The fixer still makes none.
- A letting-a-plan-mark-a-measurement-as-due-after-review change (#359) is not made; keeping the checkout is.

## To check by hand

- The cluster-fan boilerplate and the self-check fork boilerplate in `burler-fix-self-check.md` carry the same throwaway-repository wording.
  Check that they match, and that the removal exception added to the self-check's write surface does not contradict the "nothing else" of the write-surface rules above it.
- Check that every stencil that tells an agent to remove a throwaway repository says `rm -r` on its literal path, and none says `rm -rf`, which the shell guard denies.
- None of the new stencil text was exercised in a live run; the effect on fixer behaviour is unmeasured.

## Merge danger

**Door:** two-way
**Blast radius:** prompts
