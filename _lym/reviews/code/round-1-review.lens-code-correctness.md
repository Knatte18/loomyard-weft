```yaml
lens: code-correctness
outcome: reported
```

My task: the code-correctness lens. I walked each branch the diff adds or changes, ran one concrete case through each, and report the results below.

**List: each branch, the case I ran, and whether it is correct**

1. `burler-step-fix.md` red-check, steps 3–4, restoring edit fails. I took the trailing-space case: the restoring Edit does not match. Step 4 requires reading the result, restoring again and checking again, and sends the commit in a later message, so the break is never committed. Correct.
2. Red-check under overlay scope, where `fixScopeRules` says "you run no git commands at all". Step 3's `git diff` is gated by "where your fix-scope rules let you run git". The restore-point paragraph is gated by "Where your fix-scope rules have you commit", so neither branch asks for git. Correct.
3. Red-check under source scope, real change committed first. I followed: commit, break, test fails, Edit back, `git diff` empty, nothing to commit. This is consistent with the source scope's commit-once-green and no-fold rules in `prompt.go:360-371`. Correct.
4. `_lym` rule with `git -C _lym rev-list --count HEAD`, `log` and `show`. None of them writes refs, the index or files. The `git status` exclusion is right, since status refreshes the index. Under overlay scope the rule is gated by "Where your fix-scope rules let you run git". Correct.
5. Fork runs `rm -r .scratch/gitcheck-&lt;lens&gt;`. `forkViolation` (`cluster.go:904-926`) counts only write/edit tool calls and git-mutating commands. A Bash `rm` is neither, so the audit passes. GNU `rm -r` without `-f` and with a non-tty stdin does not prompt on the read-only `.git/objects` files. Correct.
6. Fork dies, times out or returns no report after `git init .scratch/gitcheck-&lt;lens&gt;`. The fixer (`burler-fix-self-check.md:24`) and the handler (`burler-cluster-fan.md:31`) remove only repositories "a fork's report names". A fork with no report named none, so its repository stays on disk. **Not correct**: finding F1.
7. Self-check fixer under overlay scope with a fix fan, removing a named leftover repository. The rendered write surface is "exactly the target paths and the self-check's lens reports plus the fixer-report — nothing else" (`prompt.go:378-380`). `burler-fix-self-check.md:24` orders a removal without naming it as an exception. The handler's stencil does name it as one (`burler-cluster-fan.md:30-31`). The two instructions contradict, so a fixer that obeys the write surface leaves the repository. **Not correct**: finding F2.
8. Hardener sabotage (`hardener-recipe.yaml:142-145`): break, see the test fail, restore, read the restore and `git diff` results, commit in a later message. The real change is committed before the sabotage, so the diff is empty after the restore. Correct.
9. Merge-base figure, reviewer side (`burler-review-format.md`) and fixer side (`burler-step-fix.md:52-54`). The reviewer files it as class `decision` and the fixer defers it with the figure and commit named. No branch answers from the installed binary. Correct.
10. `doc.go:272` "under `.scratch`". The audit allows a repository the fork created at any path. The sentence states a permission, not a restriction, so it does not misstate the code. Correct.
11. Parent-made checkout (`orch-role.md:328-329`, `webster-body-implementer.md:168-170`): the implementer reports a card done and the orch keeps the checkout until Code-Review ends. I found no other release rule that triggers earlier. Correct.

**Findings**

- **F1.** severity: LOW. class: design. Location: `contracts/stencils/burler/burler-fix-self-check.md:24` and `contracts/stencils/burler/burler-cluster-fan.md:31`.
  - Summary: leftover removal covers only repositories a fork's report names. A fork that dies, times out or returns no report leaves its throwaway repository under `.scratch` with no one assigned to remove it, which is the litter the entry asks to end.
  - Evidence: `burler-fix-self-check.md:24`, "remove each throwaway repository a fork's report names"; `burler-cluster-fan.md:31`, same wording. `doc.go:265`: a fork that returned no report is only a warning.
  - Fix: have the fixer and the handler also remove `.scratch/gitcheck-&lt;lens&gt;` for each lens whose fork returned no report. This needs the fork stencil to make that literal path required rather than "such as".
- **F2.** severity: MEDIUM. class: consistency. Location: `contracts/stencils/burler/burler-fix-self-check.md:24`.
  - Summary: under overlay scope the fixer's write surface is "nothing else" beyond the targets, the lens reports and the fixer-report. The self-check now orders the fixer to `rm -r` leftover fork repositories without naming that as an exception, so the two rules contradict.
  - Evidence: `internal/burlerengine/prompt.go:378-380`, the overlay write surface ending "nothing else"; `burler-cluster-fan.md:30-31`, where the handler gets the removal as an explicit exception to "nothing else" and the fixer does not.
  - Fix: in `burler-fix-self-check.md:23-24`, name the removal as the one exception to the write surface's "nothing else", worded as in `burler-cluster-fan.md:30-31`.

Tool calls: none.
