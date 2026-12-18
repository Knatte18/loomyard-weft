# Code-burler-fix gate lints no comments, so lint-comments refusals cost extra gate runs

`burler-fix-gate-no-comment-lint` · Task · bug, gate, burler, lint · draft

Depends on: [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md), [`gate-place-ignores-host-load`](design-gate-place-ignores-host-load.md), [`farm-vcs-stamp-cost-split`](design-farm-vcs-stamp-cost-split.md), [`landing-cpu-baseline-noise-stops`](design-landing-cpu-baseline-noise-stops.md), [`farm-skipped-tests-hide-failures`](design-farm-skipped-tests-hide-failures.md), [`burler-fix-rerun-no-review`](design-burler-fix-rerun-no-review.md), [`pattern-md-at-headroom`](design-pattern-md-at-headroom.md), [`circling-continue-ignores-grant`](design-circling-continue-ignores-grant.md), [`round-check-unpadded-card-names`](design-round-check-unpadded-card-names.md), [`bouncer-gate-misses-guards`](design-bouncer-gate-misses-guards.md), [`burler-fix-no-accepted-review`](design-burler-fix-no-accepted-review.md)

Imported from [issue #497](https://github.com/Knatte18/loomyard/issues/497).

What happened: an agent fixing code review round 1 wrote hand-wrapped comment lines. `lym loom lint-comments` refused lines broken at a comma inside a sentence, three times, and each refusal cost a second gate run. The gate itself prints that it does not check comments for this gate:

```
gate test: --gate "code-burler-fix" lints no comments, so this call checked none; check them with `lym loom lint-comments --base <sha>`
```

Why abnormal: the comment lint is a separate step from the gate, so a comment rule failure shows only after a full gate run has passed and costs another.

What to do: run the comment lint inside the code-burler-fix gate, or make the fixer prompt run `lym loom lint-comments` before the gate; consider telling the writer the line-break rule at the first refusal with every offending line listed.

Provenance: drift-defer-parent-only/burler-code-r1.md, loomcli-core-landing-wiring/loom-halt.md