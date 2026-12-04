```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the Goal points and the added decision.

**Decisions and the changes that build them**

- **G1:** find why the lock holder's batch did not take a run already queued. Built by C1 and C2, and diagnosed in `_lym/landing/summary.md` (a holder with a fixer change never led).
- **G2:** find why a waiter queued first got the lock after the holder. No code change. The summary answers it: the holder rejoined the lock queue at the front on its return from the fixer. The Goal asks for a finding here, not a fix, so this is covered.
- **G3:** a run that arrives while the holder has the lock and has not started its verify joins that batch. Built by C1 for the incident's cause, a fixer-change holder. Batching of no-outcome holders already existed at the base.
- **G4:** a run that arrives after the verify started waits for the next batch, and that batch takes every waiter. No change. The behaviour exists at the base: `takeBatch` takes every standing no-outcome entry up to `landing.batch_max`. Nothing the Goal names shows this rule broken by anything other than the fixer-change cause.
- **G5 (Done when):** two runs within the gather window land as one batch with one verify, shown by a test in the landing queue's package. Built by C6, the new subtest of `TestFinalizeQueue_LandsABatch` in `internal/loomcli`. `internal/landingqueue` holds only the store (`queue.go`, `queue_test.go`) and cannot drive a landing, so the Finalize queue integration test is the landing queue's test home.
- **A1 (added, parent):** a judged fixer change may lead, a failing batch is bisected leader-first, and an unjudged one neither leads nor lands. Built by C1, C2, C3 and C4.

**Changes and the decisions they trace to**

- **C1:** `leadsBatch` in `internal/landingshed/finalize_batch.go:234-263`, with the Step 1d rewrite in `landUnderLock` (`finalize.go:649-653`). Traces to A1, G1 and G3.
- **C2:** `preVerifiedAtTaskHead` in `finalize_preverify.go:174-185`. Traces to A1, as the "judged at the task head" test.
- **C3:** `chainBisection.leaderFirst`, `newChainBisection(commits, leaderFirst)`, the `next` rule, and `bisectBatch` calling `holdsFixerChange` (`finalize_batch.go:189-212, 362-368`). Traces to A1 ("bisected with that run as the first suspect").
- **C4:** docs.
  - The `doc.go:95-98` text and the `landUnderLock` doc line `finalize.go:528` are forced by C1 and C3.
  - `pattern/PATTERN-landing.md` (Leader, Batch, Bisection and Alone) is the declared `PATTERN-landing` change, required by A1.
- **C5:** the `cmd/lym/filelength_test.go` ratchet, 1722 to 1717. Forced by C1 shrinking `finalize.go`.
- **C6:** tests.
  - The new integration subtest in `internal/loomcli/finalize_queue_integration_test.go:1219-1273` traces to G5 and A1.
  - The two new `TestChainBisection_FindsFirstFailingCommit` rows and the column change (`finalize_batch_test.go:311-333`) are forced by C3.

**Findings**

1. **LOW, scope.** Location: `_lym/landing/summary.md`. The earlier-same-day incident in the Goal's `## Seen` is left undiagnosed. In it, `intake-real-issue-filter` and `farm-compiler-crash-as-failure` ran separate finalize verifies side by side and restarted when `main` moved. The Goal's `## Idea` asks to find why a holder's batch did not take a queued run, and that applies to this incident too. The summary only explains the 13:40 pair and does not say whether the fixer-change cause also covers the earlier pair.
   - Evidence: `_lym/discussion/decision-record.md:12-14,20`; the summary's opening paragraph names only the 13:40 runs.
   - Fix: add one sentence to the change description saying whether the earlier pair had the same cause. If it did not, or it is unknown, defer to the parent as a board note.

No change traces to no decision. Every Goal point and the added decision are built or answered, apart from the gap in finding 1.

No throwaway repositories were created.

Tool calls:
- `ls internal/landingqueue` and a grep for batch tests: checked which package holds landing-queue tests, to judge G5's "test in the landing queue's package". My context had not listed that directory.
