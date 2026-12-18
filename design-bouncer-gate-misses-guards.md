# Failures present before code review surface only when the fixer's gate runs

`bouncer-gate-misses-guards` · Task · bug, gate, burler · draft

Depends on: [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md), [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`farm-skipped-tests-hide-failures`](design-farm-skipped-tests-hide-failures.md), [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md), [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md), [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md)

Imported from [issue #498](https://github.com/Knatte18/loomyard/issues/498).

What happened: two runs reached Code-Burler-Fix with failures the earlier code-review rows never showed. One note says a reachability guard in `cmd/lym` failed because `sandboxhub.Permits` had lost its only production caller. The other says tests in `internal/burlerengine` failed because `template_test.go` lacked include entries for two fragments added to burler stencils. Both notes say the review did not raise it, and the second says it surfaced only when a finding's fix pulled the package into the gate.

Why abnormal: Code-Bouncer ran before the review and the fix, yet the failures stayed hidden until the fixer's gate, so the fixer had to repair outside its findings.

What to do: check which packages the Code-Bouncer gate covers for a change (guards in `cmd/lym` and packages whose test data depend on changed stencils), and whether a stencil or caller change should select those tests.

Provenance: drift-defer-parent-only/burler-code-r1.md, stencil-shared-code-rules/burler-code-r1.md