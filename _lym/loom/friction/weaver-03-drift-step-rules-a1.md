# Card 3's gate counts a test the next card pays for

Card 3 adds `TestStepRules`, so its card gate failed on the test-count budget: 269 declared against 266 at the merge base.
The cards that delete tests come after it in the same batch, so nothing inside card 3 could clear the finding short of raising the baseline.
I committed card 3 with that one finding open and no raise; card 4's gate and the batch gate passed with no budget finding.
