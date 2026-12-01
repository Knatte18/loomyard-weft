# Gate reuses a pass of the same tree

`gate-reuse-same-tree` · Task · enhancement, gate, landing · starting · Worktree-Create

Depends on: [`gate-diff-own-packages`](design-gate-diff-own-packages.md)

## Seen (2026-12-01)

The orchestrator survey of October 2026 (yylo) skips verify when its inputs are the same as a run that passed.
The Finalize time study (`docs/research/speed/finalize-time-2026-12-01/report.md`) found the gate run 43 % of Finalize,
and named reusing the result for a tree that already passed as a way to cut it.
The gate's green record already narrows a computed scope to the diff from the newest whole-green ancestor (`internal/gatecli/scope.go`, `diffBaseGroups`),
but Finalize's gate key takes no green-ancestor base, so it reruns a tree another call just passed.

## Idea

A gate call whose tree, tiers and gate config are the same as a recorded pass skips its run and reports the earlier pass.
Finalize in particular reuses a pass of the exact tree it lands, such as the last Darn-Write or fixer gate when nothing changed since.
