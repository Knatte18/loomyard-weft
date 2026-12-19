# Fixing the test-cut-cli-misc plan, round 1

`lym loom remove-card` rewrites only the first number of a range such as "cards 18 to 20", leaving the second one stale, and leaves card numbers in table cells untouched.
Neither shows under `prose_mentions`, and `validate-plan` passes with them, so they had to be found by grep and fixed by hand.

`lym loom validate-plan` could not get a gate slot within its one-minute wait on two tries and fell back to the import-path scan for caller-uncovered.
