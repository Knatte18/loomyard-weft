# Farm gate runs skip tests that fail on the local machine, so failures pass unnoticed

`farm-skipped-tests-hide-failures` · Task · bug, gate, farm · draft

Depends on: [`peer-watch-relea-followup-e1f1b8`](design-peer-watch-relea-followup-e1f1b8.md), [`creel-machine-mail-peer-links`](design-creel-machine-mail-peer-links.md), [`peer-start-root-steps`](design-peer-start-root-steps.md), [`peer-service-pairing`](design-peer-service-pairing.md), [`guards-refused-scoper-none`](design-guards-refused-scoper-none.md), [`gate-package-rat-followup-6a6f0c`](design-gate-package-rat-followup-6a6f0c.md), [`farm-own-user-test-leftover`](design-farm-own-user-test-leftover.md), [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md), [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md), [`farm-release-swa-followup-73d2f5`](design-farm-release-swa-followup-73d2f5.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`timed-calls-on-farm`](design-timed-calls-on-farm.md)

Two gate-output faults in `internal/gatecli`, from issues #495 and #494.

## A farm skip hides a local failure (issue #495)

The farm-release-swap-back agent wrote: "An sshd test on the branch was already failing on this machine, and the farm run skips it, so it had passed unnoticed since the login became the forced command."
Farm gate output reports skips by host capability as one line among many, for example "tier1 skipped 13 tests for a missing program or host capability ... on the farm machine septim, so those tests did not run; way forward: re-run the same command with --host local".
A test that fails on the hub machine stays green through farm-routed gates for as long as the farm skips it.

Make a farm-skipped test count in the gate verdict where it matters:
the landing gate runs the farm-skipped set on the hub machine before it passes,
and every farm-routed call's summary names the skip count on a line of its own.

## Tier spelling and a carried pass (issue #494)

`lym gate test --tier tier2` is refused (it wants `--tier 2`), though gate output names tiers as `tier1` and `tier0`.
A repeat call carried the earlier pass until `--no-carry` was added, which hid the effect of debug logging the agent had just added.

- Accept the `tierN` spelling the gate prints, beside the bare number.
- A call whose tier is carried states that plainly in its output and names `--no-carry` there.

Provenance: farm-release-swap-back/burler-code-r1.md, tmuxkit-closure-cut/loom-halt-2.md, tmuxkit-closure-cut/loom-halt-3.md, costkit-kernel-counts/Darn-Write.md
