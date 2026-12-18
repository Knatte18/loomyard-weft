# Burler fix row reruns a round and halts

`burler-fix-rerun-no-review` · Task · bug, burler, shed · draft

Depends on: [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`fork-git-guard-heredoc-data`](design-fork-git-guard-heredoc-data.md), [`burler-fork-audit-bare-repo-push`](design-burler-fork-audit-bare-repo-push.md)

## Seen

On run `loomcli-core-landing-wiring` (2026-12-18), Code-Burler-Fix ran round 1 at 12:04:32Z, writing its fixer report and acceptance.
At 12:23:26Z the same row ran round 1 again, wrote a second fixer report and acceptance, and halted with
`shedadapters: Code-Burler-Fix (burler-fix): round 1 has no accepted review`.
The way forward, `lym loom goto`, is refused for a batten run: `lym shed goto <slug> --to Code-Burler-Review` from the task worktree worked, and `lym loom resume` then found the run already running.

## Idea

Find why the fix row reran a round it had finished instead of moving to the next review,
and make the halt's way forward name the verb that serves the run's recipe.
