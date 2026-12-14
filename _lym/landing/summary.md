# loom: retry a plan-ahead mark write whose board push was deferred

A held board write lock defers the push of a board commit, and that hold passes by itself.
The write of the plan-ahead mark was made once, so `Dependency-Await` halted with a hard failure
that asked for a manual `lym board sync`.
`Ahead-Check` writes the mark through the same setter.

- The setter now makes the write again after a deferred push, up to four writes in all with 10 seconds between them.
  Any other error ends it at once.
- A push still deferred after the last write is classed with the new transient class `board-push`,
  so the run can re-step it.

Closes #460

## Design decisions

- A write made again with an unchanged mark commits nothing and pushes the commit that stands.
  The retry and the re-step both rest on this.
- The retry is in the plan-ahead mark's setter alone.
  Other board writes are attempted as often as before.
- The class follows the error, not the row: `shedtransient.Class` classes any error wrapping
  `boardengine.ErrPushDeferred` as `board-push`, unless a class was already set closer to the failure.
- A deferred push can also come from an uncommitted change on a file the replay touches.
  That cause need not pass by itself, and it gets the same retry and class.
- No cancel ends the waits, so a cancelled run can still wait up to 30 seconds in them.
  No context reaches the setter.

## To check

- No test fails if `aheadOfSetter` (`internal/loomcli/aheadwiring.go`) stops routing `SetAheadOf` through
  `writeThroughDeferredPush`: the retry is tested with a stand-in write and a stand-in sleep.
  Check the wiring by reading it.

## Merge danger

**Door:** two-way
**Blast radius:** shed
