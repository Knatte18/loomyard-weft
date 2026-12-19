# Card 19 — shed-producer-rules

**Create:**
- `plan:internal/battenshed#producerVerdict` -> `type producerVerdict int`
- `plan:internal/battenshed#createVerdict` -> `func createVerdict(err error, cancelled bool) producerVerdict`
- `plan:internal/battenshed#teardownVerdict` -> `func teardownVerdict(reason string, err error) producerVerdict`
- `plan:internal/battenshed#TestProducerVerdicts` -> `func TestProducerVerdicts(t *testing.T)`

**Edit:**
- `internal/battenshed#worktreeCreateProducer.Call`
- `internal/battenshed#worktreeTeardownProducer.Call`

**Uses:**
- `internal/battenshed/doc.go`

**Intent:**
Move the create and teardown producers' classification of a step's end into pure functions (D1), in a new production file `internal/battenshed/producer_rules.go`.
Confirmed against the code: neither producer retries within a call; a stuck verdict is retried by the next `Call`, so the rule is the classification.

- `createVerdict` is the switch of `worktreeCreateProducer.Call` after the cancel checks: a cancel ends cancelled, a `*primeLockFailure` is a hard error, a `*PrimeLockBusyError` is stuck, a `*PreconditionError` is a halting stuck, any other error is stuck with its text verbatim, and nil is done.
  These error types are this package's own, so the rows build them; `cancelled` is the method's `cancelErr` answer.
- `teardownVerdict` is the classification `worktreeTeardownProducer.Call` makes of each step's `(reason, err)`: an error is a hard error, a reason is stuck, and none goes on.
  Cancellation stays where the method checks it today, `entryErr` at entry and `cancelErr` once after every step (`teardown.go:102-147`), so a cancel between steps still shows only as a step's error and no `cancelErr` read is added.

Behaviour does not change.

`TestProducerVerdicts`, `tier0`, is one table test with a subtest per function.
Its rows carry the cases of the `TestWorktreeCreate_*` tests (errors stuck verbatim, an acquire error, a cancel before, during and after) and the `TestWorktreeTeardown_*` tests (a shutdown failure, a remove failure, a false level, the prime lock dispositions); the teardown cancel cases stay in the method and are rows of card 21's teardown table.
It adds about 0.1 s to one `tier0` run.

**ImpactSummary:** the two producers' `Call` methods call new pure classifiers; no signature change, no caller outside `internal/battenshed`.
