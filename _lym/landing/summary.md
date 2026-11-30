# Render agent prompts first; hand over on a newer stencil board copy

`stencilstore` refuses to render a board copy that a newer build wrote (`NewerBoardCopyError`),
which a long-lived run driver can hit after a stencil change is deployed.
The arbiter and tackler calls wrote their attempt record before they rendered the prompt,
so a render failure left an attempt with no agent that still counted against the spawn budget.
The driver then handed the run back, although the refusal is cleared by restarting on the current binary,
which the driver can do itself.
This is the likely cause of the missing arbiters in #319;
the error text from those runs was not kept.

## What changes

- **Render first.** `shedarbiter.Call` and `sheddriver.TacklerCall` render their prompt before they write the attempt record.
  After the render the order is unchanged: attempt record, prompt file, spawn, strand recorded.
  A render failure of any kind now leaves no attempt on disk,
  so it spends no spawn and leaves nothing for a later call to attach to.
- **Hand over on a newer board copy.** When the arbiter's or the tackler's call returns an error wrapping `stencilstore.NewerBoardCopyError`,
  the driver hands the run over to a fresh driver of the on-disk build through the existing hand-over.
  It first retracks the stop under `stopclass.ClassStaleBuild`, replacing any review or budget escalation class,
  so the hand-over counts as no halt at the row.
  At an awaiting review escalation the rule table reaches the arbiter before its build-changed hand-over row,
  so a stale driver there never handed over.
- **Bounds.** Only that error type takes the new path, and the driver still hands back when:
  - no hand-over seam is wired, as with batten's driver;
  - the on-disk build cannot be read, or is the running build;
  - the settle records cannot be read;
  - the settle records already hold a hand-over at the stop's key under the on-disk build's label;
  - the hand-over cannot be recorded.

  The handling of every other error from those calls is unchanged.

## Design decisions

- `handOver` is split so both paths share the recording, park, lock release and successor spawn (`handOverTo`).
  If the hand-over record cannot be appended, the stop is retracked under a class for a stop that is not handed over:
  on the new path the class it held before,
  and on the build-changed path the class `classOf` derives from the stop alone.
- The new path holds any pause before it reads the on-disk build,
  so a build deployed during the pause is the one handed to.
- The new path reads the settle records itself rather than using `driveFacts.HandedOver`,
  which is computed only for a stop `binaryEligible` admits; an awaiting escalation is not one.
- One `TestCall_SpawnPath` row checked that the amendment target was read after the attempt record existed.
  That order no longer holds, so the row now checks that the target is read at the spawn and reaches the prompt.

## Tests

- `TestCall_RenderFailureSpendsNoSpawn` (`internal/shedarbiter`) and `TestTacklerCall_RenderFailureSpendsNoSpawn` (`internal/sheddriver`)
  fail the render with an empty stencils directory.
  They check that no attempt is recorded, and that a next call with a budget of one spawns a fresh agent as attempt 1.
- New `TestGoDriver_Settle` rows check that the arbiter's refusal at an awaiting review escalation
  hands over as `stale-build` with no halt counted at the row,
  that the tackler's refusal hands over the same way,
  and that a stop already handed over under the on-disk build hands back.
  Other new rows cover a pause and the remaining hand-back cases.

## Not exercised

- The hand-over tests drive the driver through its seams with a constructed `NewerBoardCopyError`.
  No real successor driver was started against a newer board copy.
- The rows that change the settle records' permissions are skipped on Windows and as root.

## Merge danger

**Door:** two-way
**Blast radius:** shed
