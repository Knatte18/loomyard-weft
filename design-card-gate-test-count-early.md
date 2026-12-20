# Card gate fails the test-count budget on tests a later card of the batch deletes

`card-gate-test-count-early` · Note · bug, gate, webster

Imported from [issue #533](https://github.com/Knatte18/loomyard/issues/533).

**What happened.** A card gate failed on the test-count budget ("269 declared against 266 at the merge base") for a card that adds a test.
The cards that delete tests come after it in the same batch.

**Why it is abnormal.** Nothing inside the card could clear the finding short of raising the baseline.
The agent committed the card with the finding open and no raise; the next card's gate and the batch gate passed with no budget finding.

**What to do.** Judge the test-count budget at the batch gate, or let a card gate count the deletions that later cards of the batch declare.

Provenance: test-cut-cli-misc/weaver-03-drift-step-rules-a1.md
