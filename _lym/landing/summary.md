# Drift halts: follow renamed tests, retry slow capture, hold Darn-Write

Three Drift halts that needed a human no longer do.

Closes #322
Closes #358
Closes #349

## Renamed or split tests are not loosened

The Drift-Recheck judge halted a run for a "loosened" test whose renamed successor still held the check.
The judge template now says an assertion is carried when another test holds it, including a test the diff renames the old test to or splits it into in the same file.
It names the carrying test in the file's `reason`, and lists a file under `carried_by` only when the carrying test is in another file.
A rename or split with every check still held needs no `Loosened-Check:` trailer.
`loom-fragment-loosened-check.md`, the fragment the fixer prompts carry, and the code-review rubric say the same,
so the fixer, the reviewer and the judge agree on what needs a trailer.

## Capture start retries a slow child, ends a missed one and waits out a queued one

`driftengine.StartCapture` used to halt when the capture child did not record its start within the window, and left the child running.
That child could capture later, over a run that had resumed and moved on.

- A child that misses the start window is ended through the new `runproc.EndRecord`, which ends one record by pid.
  A second capture child of the same owner is left alone.
- A fresh child is then started once more; two missed starts are an error.
- If the ended child recorded its start while it was being ended, the start fails instead of starting a fresh child over its baseline.
- The child queues for a gate slot before it takes the capture lock, so a healthy queued child is not a missed start.
  While the child's wait record shows in the worktree's gate wait directory, the start window does not run.
  The start checks the queue from one second, doubling to thirty, and the window starts over once the child leaves the queue.
- `lym drift capture` passes the caller's keep-warm cap as `QueueCap`.
  Past the cap the child is left to queue, and the call returns `state: "queued"` with the child's pid and a way forward, as `ErrChildQueued`.
  `loomcli`'s wiring for the Drift-Baseline start passes the wait directory and sets no cap, so it waits as long as the child stays queued.
- A read of the wait records that fails keeps the last answer for two reads in a row; the third failed read reads the child as no longer queued.

## A stuck Darn-Write drift gate holds its halt for `lym drift amend`

When the Darn-Write drift gate ran out of attempts, the driver re-stepped the row, so the writer re-ran the gate on the same findings.
`lym drift amend` is admitted only at the row's halt, which never stayed open.

- A new Stuck cause, `gate-parent` (`shedengine.StuckGateParent`), names a gate that ran out of attempts on an entry
  that only an amendment of the drift expectation by the caller of `lym drift amend` can clear.
  `MultiLLMProducer.ParentSettlesGates` names those entries; the Darn-Write entry names `drift`.
  Any other exhausted gate keeps `gate-attempts`.
- The shed driver hands such a Stuck back and classes it as a run question, so the row stays blocked until whoever runs `lym drift amend` has amended and resumed the run.
- The status spec lists the new `stuck_cause` value; the darn recipe comment, the shed-driver pattern and the `sheddriver` docs say the same.

## Design decisions

- The start window and the queue are separate clocks, so a long queue never reads as a slow start, and a slow start is not mistaken for a queue.
  A child never seen queued runs out its window.
- Ending the missed child goes through `runproc`, the one owner of run process ends, with a new verb rather than an ad hoc kill.
- Only the drift entry holds its halt for an amendment; a failing verify gate still re-steps in a fresh session.

## To check

- Known gap: the queue-wait paths of `StartCapture` have no direct test.
  Look at `awaitStart` in `internal/driftengine/spawn.go` and `spawn_test.go`.
- Known limitation: the start window does not count the part of the queue wait that was already spent when the child left the queue,
  so the window starts over in full after a long queue (`awaitStart`).
- Known gap: `contracts/specs/loom-status-spec.md` lists `gate-parent` as a `stuck_cause` value but does not say which gate failure names it.
- Run a real `lym drift capture` against a busy gate and check it returns `state: "queued"` at the cap.
  This was not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** loom
