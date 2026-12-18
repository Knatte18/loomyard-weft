# Gate placement ignores host load and a farm stuck in trim

`gate-place-ignores-host-load` · Task · bug, gate, farm

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md), [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`farm-release-swap-back`](design-farm-release-swap-back.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md), [`farm-skipped-tests-run-local`](design-farm-skipped-tests-run-local.md), [`neve-gate-parallelism-bench`](design-neve-gate-parallelism-bench.md), [`tmuxkit-closure-cut`](design-tmuxkit-closure-cut.md), [`hubforge-pair-templates`](design-hubforge-pair-templates.md), [`git-lookups-in-process`](design-git-lookups-in-process.md), [`costkit-kernel-counts`](design-costkit-kernel-counts.md), [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`farm-skipped-tes-followup-03762e`](design-farm-skipped-tes-followup-03762e.md)

## Seen

A finalize gate's whole-tree tier 2 run in run-machinery-core, started 2026-12-18 08:11 on Neve, stayed local.
Its placement trace (`local_finish_s`, `farm_finish_s`) shows why:

- local estimate 323 s, with no wait;
- farm estimate 528 s, since its wait was put at 204 s: Septim's farm stood in trim,
  "the caches hold 8211 MB, over their bound of 8192 MB; new runs wait for the active runs to end".

The run took more than 17 minutes on Neve, whose load stood near 50 with other gates and runs.
Septim's farm had 8 slots, 2 held.

## Idea

Two separate faults, one note each would also do:

- The local estimate takes the package costs as they ran on a quiet machine.
  Scale it by the host's present load, or by how the last local runs overran their estimate,
  so a loaded Neve stops winning against a farm that waits a few minutes.
- A farm whose caches pass their bound by a few MB holds every new run until the active ones end.
  Today the scheduler (`lymnet/farmserve/scheduler.go`) trims only once no run holds slots,
  so that no trim removes a cache file a running build reads.
  Trim continuously instead: start a trim of what no granted run uses once the caches pass a lower mark,
  such as 80 % of the bound, while runs keep starting,
  so the farm reaches the hold at the bound only when the trim cannot keep up (operator, 2026-12-18).
