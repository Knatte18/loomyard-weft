# Pause lift resumes only the stops the pause caused

When a `lym tender pause` lifted, the dobby resumed any stop a run had made while the pause covered it.
That included an awaiting hand-off, and a block or failure the pause did not cause.
The lift's pass then resumed such a run without anyone deciding it should go on.

Now a stop counts as the pause's hand-back only when the pause caused it:

- a paused stop;
- a failed or blocked stop that batten marked as a pause refusal.

An awaiting stop never counts.
A failure or block without the mark stays stopped after the lift, for the orch or the operator to settle.

## What changes

**A refusal mark in shed.**
`internal/shedengine/refusal.go` declares `RefusalKind`, a closed set holding `RefusalPause`, with `MarkRefusal` and `RefusalOf`.
A producer error carrying the mark is persisted with its kind in the status's new `refusal` field.
Every other status write clears the field: a later step, a goto, a relaunch and `WriteFailedStop`.
Readers tell the cause by this declared kind, never by the error text.

**The start refusal names its kind.**
`lym loom start` and `lym loom resume` refuse a run a live pause covers with the envelope kind `paused` (`shedrun.StartPausedKind`).
Batten's child spawn reads that kind and marks the error `RefusalPause`.
The failed Run-Shed status it leaves therefore reads as a stop the pause caused.

**The dobby's hand-back rule.**
`RunView` gains `PauseRefusal`, read from batten's status.
`nextPauseEpisode` sets a hand-back only for a stop that `handedBackByPause` accepts.
A covered run that moves to any other stop is left with no hand-back, so the lift resumes nothing.

The `dobbyengine` and `shedengine` package docs describe the rule and the mark.

## Design decisions

- The mark is a field of its own, not a new transient class.
  Readers treat a non-empty transient class as a failure a retry may clear, and a pause refusal is not one.
- Shed records the mark only on a failed write, so no blocked status carries it today.
  The dobby still accepts a marked blocked status, since that is the rule the mark exists to serve.
- Batten raises a pause refusal only at the child spawn: the child's start refuses because a pause began after batten's own coverage check.
  Batten's other waits under a pause hold the run running and make no stop.

## To check by hand

- A failure inside the child run that a pause refusal caused, such as a session open refused under the pause, is not marked.
  Batten's own status stays at Run-Shed for it, so the dobby sees no stop of batten's to resume; decide whether that is the intended reading.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
