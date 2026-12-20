# validate-plan falls back to the import-path scan when no gate slot frees within a minute

`validate-plan-slot-wait-fallback` · Task · bug, loom, quarry, gate · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`cost-finding-baseline-provenance`](design-cost-finding-baseline-provenance.md), [`farm-vet-truncated-cgo-file`](design-farm-vet-truncated-cgo-file.md), [`farm-skew-refusal-way-forward`](design-farm-skew-refusal-way-forward.md), [`landing-lock-held-through-outage`](design-landing-lock-held-through-outage.md), [`remove-card-ranged-references`](design-remove-card-ranged-references.md), [`landing-batch-ke-followup-377eee`](design-landing-batch-ke-followup-377eee.md), [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md)

Imported from [issue #532](https://github.com/Knatte18/loomyard/issues/532).

**What happened.** From the note: "`lym loom validate-plan` could not get a gate slot within its one-minute wait on two tries and fell back to the import-path scan for caller-uncovered."

**Why it is abnormal.** On a busy hub the caller-uncovered check silently depends on load: the plan is judged by the weaker scan instead of the intended one, and a retry hits the same limit.

**What to do.** Queue for the slot longer, or run the check without a gate slot, and make the result say clearly that it is the weaker one.

Provenance: test-cut-cli-misc/burler-plan-r1.md
