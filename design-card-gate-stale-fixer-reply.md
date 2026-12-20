# Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding

`card-gate-stale-fixer-reply` · Task · bug, gate, webster · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`lym-long-lived-heap-cut`](design-lym-long-lived-heap-cut.md), [`gate-test-output-hint`](design-gate-test-output-hint.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md), [`cost-finding-baseline-provenance`](design-cost-finding-baseline-provenance.md), [`farm-vet-truncated-cgo-file`](design-farm-vet-truncated-cgo-file.md), [`farm-skew-refusal-way-forward`](design-farm-skew-refusal-way-forward.md), [`landing-lock-held-through-outage`](design-landing-lock-held-through-outage.md)

Three card gate defects from the test-cut-cli-misc run.

## Stale fixer reply (issue #535)

A later card gate call printed a fixer reply saying the card gate "did not run" (farm build mismatch),
although the same output listed passing tier runs, so the reply described an earlier state.
Attach a fixer reply only to the call and tree it was produced for, or mark it as coming from an earlier call.

## Unformatted file left by the cold fixer (issue #534)

A card gate's cold fixer edited a test file and left a short variable declaration with no space after `:=`,
which `gofmt` rejects, and the gate still passed.
Run `gofmt` over the files a cold fixer edits, or make the card gate check formatting.

## Test-count budget judged before the batch's deletions (issue #533)

A card gate failed on the test-count budget ("269 declared against 266 at the merge base") for a card that adds a test,
while the cards that delete tests come after it in the same batch.
Nothing inside the card could clear the finding short of raising the baseline;
the next card's gate and the batch gate passed with no budget finding.
Judge the test-count budget at the batch gate, or let a card gate count the deletions that later cards of the batch declare.

Provenance: test-cut-cli-misc/weaver-30-beam-tick-flow-a1.md, test-cut-cli-misc/weaver-03-drift-step-rules-a1.md
