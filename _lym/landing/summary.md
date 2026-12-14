# Wait out a held board lock at the plan-ahead mark, else fail transient

A Dependency-Await row halted `failed` with a hard producer failure when it cleared the plan-ahead mark while another board push held the board lock:

```
loomshed: Dependency-Await: clear the plan-ahead mark: board: a held board lock deferred the push of the commit, and the board is still ahead of origin: run `lym board sync`, then re-run the verb
```

A held board lock passes by itself, so the row should wait it out, and a push that stays deferred should be an outcome a re-step clears rather than one that asks for a manual sync.

## What changes

- **The row waits for the lock.**
  The plan-ahead mark's setter in `internal/loomcli/aheadwiring.go`, shared by the Ahead-Check, Ahead-Await and Dependency-Await rows, now makes its board write again after a 10-second wait while the push stays deferred, up to four writes.
  A write made again commits nothing new and pushes the commit that stands, so once the lock passes the write goes through.
  Any other error ends the retries at once.
- **A push still deferred is transient.**
  `shedengine` gains the `board-push` transient class, and `shedtransient.Class` maps `boardengine.ErrPushDeferred` onto it.
  A row that still cannot push after its retries now fails as a `transient-stop` rather than a `producer-hard-failure`.
  The step loop re-steps it once, and the re-step makes the write again.

## Design decisions

- The retry lives in the row's seam, not in the board's pushed-write path, so other pushed board writes (owner writes, a landing's done mark) keep their present timing.
- `board-push` is not driver-bounded: the Go driver's rule table has no row of its own for it.
  The step loop's single re-step settles it, and a stop that outlasts that goes to the tackler like any other transient error.

## Tests

- `TestClassAndMark` in `internal/shedtransient` gains a row: a wrapped `ErrPushDeferred` classes as `board-push`.
  It fails on the base, where the class does not exist and the error was unclassified.
- `TestWriteThroughDeferredPush` in `internal/loomcli` covers the retry: a write that lands at once, one deferred twice then landing, one deferred on every attempt, and an unrelated failure.

## Merge danger

**Door:** two-way
**Blast radius:** loom
