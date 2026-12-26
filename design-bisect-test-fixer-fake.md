# The failed-batch landing test fakes the seat engine

`bisect-test-fixer-fake` · Task · bug, testkit · draft

Depends on: [`flaky-tests-weekly-2026w52`](design-flaky-tests-weekly-2026w52.md), [`fixture-kill-wait-flake`](design-fixture-kill-wait-flake.md)

`internal/loomcli/finalize_queue_bisect_test.go` runs the culprit leader through its fixer step on `spentFixerSeats`, declared in `finalize_queue_integration_test.go`. The type stands in for `internal/seatengine`, a module of this repository, which `PATTERN-test-stand-ins` bars. It came with `cf0119f0a`, two days after the rule (`6cd2546f7`), and its comment claimed a stated exception that the rule does not hold. The comment is corrected; the fake stands.

## The change

Either drive the fixer step through the real seat engine over an outside stand-in and recordings that already exist, or end the phase before the fixer starts and drop the fake. The phase must still hold that a culprit leader lands nothing, that its merge record names the chain base and that its failure record names the first chain commit. `finalize_queue_integration_test.go` uses the same fake as the default seats of its other phases.