---
dispositions:
  - id: F1
    disposition: disputed
    ground: premise false
    rebuttal: "The pusher started for a deferred claim does not defer again and exit while the lock holder holds the board write lock. Its push step first commits dirty files under a blocking acquire of that lock, so it waits for the holder to release and then pushes. Should a new holder defer that push, the deferral returns as an owed failure, which the pusher retries after its interval. The wording that the pusher carries the commit holds."
    evidence:
      - internal/loomcli/pusher.go:167
      - internal/boardengine/sync.go:38
      - internal/boardengine/sync.go:54
      - internal/boardengine/sync.go:80
      - internal/lock/lock.go:36
      - internal/fabricengine/pushclassified.go:581
      - internal/fabriccore/failedpush.go:180
      - internal/runpusher/run.go:288
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F2 and F3, commit `adba501ae`: `pushOwnerCommit` in `internal/boardengine/ownerset.go` logs a warning when `SpawnSync` returns an error,
  and its deferral log line no longer names a held lock as the cause.
- F4, commit `aac1168cf`: the `ClassBoardClaim` comment in `internal/stopclass/stopclass.go` names only a claim push origin refused over a moved ref.
- S1 and S2 from the self-check, commit `39e5db6bd`: the owner-write paragraph of `internal/boardengine/doc.go` excepts a claim from the deferred-push refusal (S1).
  The concurrency section there and the `SetOwners` doc state the claim exception for any standing deferral, not a held lock's alone (S2).
- S3 from the self-check: `_lym/landing/summary.md` lists `stopclass.ClassBoardClaim` among the rewritten doc comments.
  `lym loom validate-description` passes.

No test was added or changed, so no red-check applies, and no check was loosened.

Gate: `lym gate test` passed at tier0 on `internal/boardengine` and `internal/stopclass`, and again on `internal/boardengine` after `39e5db6bd`.
`TestSetOwners` passed at tier 1 on the F2 and F3 change before its commit.

Not changed, seen by one fork outside its lens and raised by no finding:
the comment at `internal/battencli/wire.go:1037-1039` says the claim records this machine as the owner, that a failed push refuses the row,
and that the synchronous push tells another machine who owns the entry.
A claim records no owner, and a deferred claim push now lets the row go on.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings; its note outside the lens is the `wire.go` comment above.
- fix-consistency, LOW, `doc.go` owner-write paragraph lacks the claim exception (S1): fixed.
- fix-consistency, LOW, `SetOwners` doc and concurrency section name only a held lock (S2): fixed.
- fix-consistency, LOW, change description omits the `ClassBoardClaim` doc (S3): fixed.
- fix-affected-set, LOW, `doc.go` owner-write paragraph lacks the claim exception (merged into S1): fixed.
- fix-affected-set, LOW, `SetOwners` doc and concurrency section name only a held lock (merged into S2): fixed.

## Disputed

- F1, premise false: see the frontmatter entry.
  The review traces the spawned pusher to `coalescePush` returning on no progress, but the step it runs takes the board write lock, blocking, before it pushes.

## Deferred

None.

## Rulings

None.
