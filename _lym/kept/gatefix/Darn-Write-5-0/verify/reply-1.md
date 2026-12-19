Fixed `contracts/stencils.TestJobTexts_NoNewRepeatedLine`.
`loom-rubric-code-review.md` repeated the fragment's line on a finding that asks for a test, so I removed the rubric's copy.
The rubric still points at `loom-fragment-test-economy.md` and its review list, which states the line.
The fix is committed.

`lym gate test ./contracts/stencils` and `lym gate test --gate darn-write` reported no failures.
The farm skipped 7 tests for a missing program or host capability, and 6 of them ran on this machine.
`internal/gatecli TestNextestJUnitContract` ran on neither, because `cargo` is not on PATH.

I left no failure unfixed.
