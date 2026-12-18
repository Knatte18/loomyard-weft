# Package costs differ by host through VCS stamping

`farm-vcs-stamp-cost-split` · Task · bug, gate, farm, testkit · draft

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`farm-release-swap-back`](design-farm-release-swap-back.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md), [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md), [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md), [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md), [`hubforge-pair-templates`](design-hubforge-pair-templates.md), [`git-lookups-in-process`](design-git-lookups-in-process.md), [`costkit-kernel-counts`](design-costkit-kernel-counts.md), [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`batten-fabric-test-restructure`](design-batten-fabric-test-restructure.md), [`farm-skipped-tes-followup-03762e`](design-farm-skipped-tes-followup-03762e.md), [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md)

## Seen

`internal/testkit/lymbin` costs 20 processes and 12 git calls on Septim's farm and 8 and 0 on Neve, on every branch.
Its tests build `./cmd/lym` three times.
On Septim each build stamps VCS info and runs git about four times, and costkit counts each git start as a process too.
The package baseline in `_bolt/.lym/gate/package-baselines.json` was recorded on Neve,
so every farm run of the package fails its budget; tmuxkit-closure-cut raised the baseline on 2026-12-18 to get past it.

## Idea

Make a package's cost the same on every host:
build the test binaries of lym with `-buildvcs=false` (or the same VCS setting on every host),
so a farm run counts what a local run counts.
Then lower the raised baseline back to the counts a farm run and a local run share.
