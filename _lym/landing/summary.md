# landingshed: a run with a verified fixer change may lead a landing batch

On 2026-12-04 two runs reached Finalize on `main` three seconds apart and verified one after the other instead of as one batch.
The finalize verify took 6 to 9 minutes in that incident, so each missed batch cost a landing a second verify.
The incident's cause is not confirmed.
This change closes one path by which a queued run was missed:
a run whose queue entry held a fixer change never led a batch, however its fixer change fared, so it took the lock and verified alone.

Now a run whose fixer change the pre-verify has passed at the branch head may lead a batch of the queued runs.
A run whose fixer change no pre-verify has passed still neither leads nor lands in a batch.
The plain case, two runs with no fixer change reaching Finalize on one parent, is untouched by this change.
The existing `TestFinalizeQueue_LandsABatch` subtests in `internal/loomcli` cover it.

## What changes

- `leadsBatch` in `internal/landingshed/finalize_batch.go` replaces the inline leader test in `landUnderLock`.
  A run with no outcome and no fixer change leads as before.
  A run holding a fixer change leads only when `preVerifiedAtTaskHead` reports that this pass's pre-verify passed at the head as it stands.
  Its queue entry's outcome is then cleared, so other leaders see it as an ordinary member.
- `freeLeaderLock` frees the lock for a leader that lands nothing, such as one whose own work does not merge onto the chain.
  A leader holding a fixer change gets its failed outcome back first,
  so no other leader takes the unjudged change into a batch while the lock is free.
- A failed batch gate bisects with the leader's own commit as the first suspect when the leader holds a fixer change.
  `newChainBisection` takes a `leaderFirst` flag; with it, the first prefix gated is the leader's commit alone, then the usual halving.
  A bad fixer change therefore cannot land with other runs' commits.

## Design decisions

- Leading is allowed after the pre-verify passed rather than never, because landing speed matters more than saving the one verify,
  and bisection keeps an unsound fixer change from landing with others.
- The judged check compares the head the pre-verify passed at with the head now.
  A fixer change made after that pass is not judged, and its run does not lead.
- A run whose pre-verify still stands at the parent head keeps landing alone on that pass, as before.

## Tests

- `TestFinalizeQueue_LandsABatch` gains a case in `internal/loomcli`:
  a leader whose fixer change passed its pre-verify, while another run's landing moved the parent, lands a waiter with it.
  The gate runs once over the batch's chain commit after the pre-verify, and both runs land.
- `TestChainBisection_FindsFirstFailingCommit` covers the leader-first order, with the leader failing and with it passing.

## Docs

`PATTERN-landing.md` and the `landingshed` package doc state the new leader and bisection rules.
The `finalize.go` entry in the file-length ratchet drops with the lines the extraction removed.

## To check by hand

- The reported incident also had the waiter queued before the holder but getting the lock after it.
  This change does not alter the lock's grant order, so check that order separately.
- No run of the real queue with two live runs was made; only the integration test above exercises the path.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
