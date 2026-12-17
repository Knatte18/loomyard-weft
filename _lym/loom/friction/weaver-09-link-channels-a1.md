# Running the card gate of 9-link-channels

The first gate run stuck for the tier's 20 minute timeout in `TestPlaceTier_FarmRequestLostWithTheFarm` (`internal/gatecli`), a race in that test's fake that the card does not touch.
The gate's cold fixer raised its `choicePeriod` in `farmchoice_test.go` and left the edit uncommitted, so it went into the card's commit.
