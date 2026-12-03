# boardengine: a claim push deferred by a held lock no longer blocks

Two runs started together stopped at Worktree-Create, each time on the second run's claim:
`board: the claim was committed and its push was refused: board: a held board lock deferred the push of the commit`.
The other run's start held the board lock when the claim pushed.
The claim commit already existed, so a hand re-run of the start went on at once.

`pushOwnerCommit` in `internal/boardengine/ownerset.go` now treats such a claim as written.
When a claim's push is still deferred after its one retry, it starts the board's background pusher with `SpawnSync` and returns nil.
The pusher carries the commit to origin, as it does after any other board write.
A failure to start the pusher is logged and does not fail the claim, since the commit stays for the board's next push.

## Design decisions

- Only a deferred push changed.
  A claim push that origin refuses over a moved ref still returns `ErrClaimPushRefused`,
  and a deferred push of an owner or status write is still refused naming `lym board sync`.
- `ErrClaimPushRefused` therefore no longer covers a deferral.
  Its doc comment, the `TransientBoardClaim` comment in `internal/shedengine/transient.go`
  and the `ClassBoardClaim` comment in `internal/stopclass/stopclass.go` now name only the moved-ref refusal.
- I chose the background pusher over waiting longer for the lock inside the claim.
  The wait stays at one retry, so a claim cannot stall on a lock another start holds for long.
- The `SetOwners` doc comment and the board write section of `internal/boardengine/doc.go`
  record the claim as the one write that does not wait for its push.

## Tests

`TestSetOwners` in `ownerset_integration_test.go`: the deferred-claim case now expects nil, one retry wait and the commit in the local board.
It also checks that origin holds no such status until the pusher runs.
The deferred owner-write case still expects the refusal and that it does not match `ErrClaimPushRefused`.

## To check by hand

- Start two runs together and confirm the second reaches Worktree-Create without stopping,
  and that its claim reaches origin once the first start releases the lock.
  This was not run.

## Merge danger

**Door:** two-way
**Blast radius:** boardengine
