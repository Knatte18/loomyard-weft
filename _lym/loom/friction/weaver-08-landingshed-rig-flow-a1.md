# Running card 8's gate

The first card 8 gate spent over ten minutes in its `fixing` phase.
The cold fixer replied that the cause was a farm refusal (lym build mismatch with `septim`), not a code failure, and that it changed nothing.
Yet `internal/landingshed/broadrig_test.go` differed from what I had written: its header was re-wrapped and `newLandingDeps` gained `MergeRecordPath`.
I kept both.
