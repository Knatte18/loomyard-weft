# Gates skip tiers, so a broken guard or never-passing test surfaces only in the review fix round

`gates-skip-guards-and-new-tests` · Task · enhancement, gate, burler, loom · draft

Depends on: [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`test-prune-heavy-followup-e53fa5`](design-test-prune-heavy-followup-e53fa5.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`loomcli-test-restructure`](design-loomcli-test-restructure.md), [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md), [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md), [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md), [`hubforge-pair-templates`](design-hubforge-pair-templates.md), [`git-lookups-in-process`](design-git-lookups-in-process.md), [`costkit-kernel-counts`](design-costkit-kernel-counts.md), [`run-machinery-core`](design-run-machinery-core.md), [`autonomy-two-levels`](design-autonomy-two-levels.md), [`raddle-filed-line-false-park`](design-raddle-filed-line-false-park.md), [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md), [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md)

Imported from [issue #490](https://github.com/Knatte18/loomyard/issues/490).

## What happened

Two runs found breakage from their own earlier steps only during a code-review fix round, because no gate before it had run the tier that shows it.

Guards tier: the first `--guards` run failed on a test-only-code guard that the range had broken before the round,
since its first commit removed the last production callers of two exported functions.
The review did not raise it, and clearing it meant removing both and moving their tests before any finding could be committed.

tier2: the sandbox smoke flow had never passed as reviewed: the board upsert lacked a type label, and its pusher outlived the package.
Both surfaced only when one run of the subtest was asked for.
The round's gate calls run tier0 and guards, so neither the implementing step nor the review showed it.

## Why it is abnormal

A test that has never passed, or a guard the run broke, gets through implementation and review unseen.
The fix round then has to repair it before it can commit its findings.

## What to do

Have the implementing gates run the guards tier,
and run once every test a run adds or changes in whatever tier it belongs to, or report it as not run, so the review sees that.
