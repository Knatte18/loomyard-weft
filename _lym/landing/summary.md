# Name the way back from an over-budget halt after the parent merge

A landing step halts when, after merging the parent branch, the only test failures are packages over their time budget or cost baseline.
The halt said to cut those tests or raise the baseline and "then resume it", but named no command that returns the run to the halted step.
Its advice now names the `goto` to that step and the resume, for example:

```
run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree
```

The same halt raised without a parent merge, on the branch head as it stands, is unchanged and still says "then resume it".

A fix session's failing result no longer asks for the fixer report to be rewritten when the failure is terminal,
such as a budget-only one.
A terminal failure ends the session with no re-prompt, so no session could act on that request.

The other behaviour the two issues ask for is already on `main` and is not changed here:
such a failure halts without a fixer, and a package the change does not touch passes with a notice.

Design notes:

- `verifytree.Result.BudgetAdviceReturning` renders the advice with the caller's return step.
  `BudgetAdvice` keeps "resume it" for its other callers.
- The goto-and-resume wording, also used by the halts over a dirty parent checkout, is now one function, `gotoResumeStep`.
  The text of those halts is unchanged.

Closes #499
Closes #506

## Merge danger

**Door:** two-way
**Blast radius:** gate
