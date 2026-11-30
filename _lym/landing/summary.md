# Render agent prompts first; hand over on a newer stencil board copy

A long-lived run driver whose build predated a stencil change failed its arbiter calls without ever spawning an arbiter.
`stencilstore` refuses to render a board copy that a newer build wrote (`NewerBoardCopyError`).
The arbiter call had already written `attempt.json` before it rendered the prompt.
So each failure left an empty attempt that counted against `MaxSpawns`, and a later call read it as an arbiter that went missing.
The driver then handed the run back, even though the refusal's own way forward is to restart on the current binary, which the driver can do itself.

## What changes

- **Render first.** `shedarbiter.Call` and `sheddriver.TacklerCall` now render their prompt before they write the attempt record.
  After the render, the order is the same as before: attempt record, prompt file, spawn, strand recorded.
  A render failure now returns its error with no attempt on disk, so it spends no spawn and leaves nothing for a later call to attach to.
- **Hand over on a newer board copy.** When the tackler's or the arbiter's judge call returns an error wrapping `stencilstore.NewerBoardCopyError`, the driver hands the run over to a fresh driver of the on-disk build, using the existing hand-over.
  It first retracks the stop under `stopclass.ClassStaleBuild`, replacing any review or budget escalation class, so the hand-over counts as no halt at the row.
  This matters at an awaiting review escalation: the rule table reaches the arbiter there before its build-changed hand-over row, so a stale driver at an escalation never handed over before.
- **Bounds.** Only that error type takes the hand-over.
  The driver still hands back in these cases:
  - no hand-over seam is wired, as with batten's driver;
  - the on-disk build cannot be read, or is the running build;
  - the settle records cannot be read;
  - the settle records already hold a hand-over at the stop's key under the on-disk build's label.

  Every other judge error still hands back as before.

## Design decisions

- `handOver` is split so the new path can reuse the recording, park, lock release and successor spawn (`handOverTo`).
  If the hand-over record cannot be appended, the stop takes back the class it held before: the escalation class on the new path, and the rule-table class on the build-changed path, as before.
- The driver checks for "the running build" by comparing the on-disk build's label with `buildvcs.Running()`'s, using the same label the settle records key hand-overs by.
- The new path reads the settle records itself rather than reusing `driveFacts.HandedOver`, because the facts compute that only for a stop `binaryEligible` admits, and an awaiting escalation is not one.
- A `TestCall_SpawnPath` row checked that the amendment target was read only after the attempt record existed.
  That ordering no longer holds by design, so the row now only checks that the target reaches the prompt.

## Tests

- `TestCall_RenderFailureSpendsNoSpawn` (`internal/shedarbiter`) and `TestTacklerCall_RenderFailureSpendsNoSpawn` (`internal/sheddriver`) each run a call whose stencils directory is empty.
  They check that no attempt directory remains and that a next call, with a budget of one, spawns a fresh agent as attempt 1.
- `TestGoDriver_Settle` gains these rows:
  - the arbiter's newer-copy refusal at an awaiting review escalation hands over as `stale-build`, and its halt facts count 0 halts at the row;
  - the tackler's refusal does the same;
  - a hand-over already recorded under the same build at that stop hands back, as `review-escalation` with one halt;
  - with no hand-over seam, it hands back;
  - when the on-disk build is the running build, it hands back;
  - when the on-disk build cannot be read, it hands back.

  The settle test now wires `RecordHalt` to capture halt facts, and the on-disk build read can fail or return the running build.

## Merge danger

**Door:** two-way
**Blast radius:** sheddriver
