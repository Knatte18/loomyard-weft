# Webster fixes: cold fixer edit committed apart, Weave batch skew classed build-skew

`weave-batch-skew-misclassed` · Task · bug, gate, loom, webster, shed · draft

Depends on: [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`loomcli-test-restructure`](design-loomcli-test-restructure.md), [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md), [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md), [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md), [`hubforge-pair-templates`](design-hubforge-pair-templates.md), [`git-lookups-in-process`](design-git-lookups-in-process.md), [`costkit-kernel-counts`](design-costkit-kernel-counts.md), [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md), [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md)

Two webster fixes.

## Cold fixer leaves an edit uncommitted (issue #487)

A card gate's cold fixer edited a file outside the card's work (`choicePeriod` in `farmchoice_test.go`) and left it uncommitted,
so the edit went into the card's commit.
In another card of the same run the fixer's change was committed separately, as `16: farm-packages-move (fix)`.

After the cold fixer returns, commit what it left uncommitted as the card's `(fix)` commit before the card's own commit is made,
or refuse to go on while its edits are uncommitted.

## A build skew in a Weave batch is classed escalation-to-human (issue #485)

A run halted `blocked` at Weave with anomaly `escalation-to-human` for a stencil build skew:
the stencil was written by a newer lym build than the running one.
lym has a `build-skew` anomaly kind, and the driver hands such a run to a fresh driver when a newer build is on disk,
but `loomengine.ClassifyHalt` gives that kind to a `failed` state only.
The stop also carries two ways forward: the skew's own (restart the driver) and the generic "fix what the stop names, then re-step the Weave row".

Carry the skew class through weaver's batch stop, so a stencil or config skew in a batch is classed `build-skew`.
