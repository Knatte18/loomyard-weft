# validate-plan: bound the gate-slot wait and name check stages on stderr

`lym loom validate-plan` could run for many minutes on a loaded machine and print nothing while it did.
A run that took seconds on a quiet machine ran past ten minutes when the load average stood near 30,
and there was no way to tell a slow run from a hung one without reading `/proc`.

## Cause

The plan gate's caller-uncovered check type-loads the packages a deleted or re-signed member may be referenced from.
The slotted loader, which the CLI and the plan gates use, first takes a gate slot.
`goListLoader.acquireSlot` called `gateslot.Pool.Acquire` with `context.Background()`, so that wait had no deadline.
On a busy machine, gate test runs hold every slot for minutes at a time, and validate-plan sat in the queue behind them.
Once the slot is held, the `go list` load itself is already bounded at three minutes.

## Change

- **Bounded slot wait** (`internal/planglyph/typesload.go`).
  The slotted loader waits at most `typesSlotWait`, one minute, for a slot.
  A wait past the bound is a failed load, and caller-uncovered and delete-before-reference fall back to the import-path scan,
  the fallback a failed or timed-out `go list` load already takes.
  The wait record is still removed either way.
- **Stage reporting** (`internal/planindex`, `internal/planglyph`, `internal/loomshed`).
  `planindex.Progress` is a callback that receives the name of each check stage as it starts.
  `planglyph.NewSlottedIndex` takes one, and names the format and quarry resolve checks, the edit-test-file listing,
  the slot wait with its bound, the `go list` subprocess with its directory count and bound,
  and the reference checks or the scan fallback after the load, with the failure that caused it.
  `loomshed.PlanContext.Progress` names the run-record read, the done-card and overview-frame checks,
  the PATTERN checks, the seam-test check, the doc.go check and the rework HEAD read.
- **Stderr output** (`internal/loomcli/validateprogress.go`).
  validate-plan stays silent for its first three seconds.
  After that it writes `validate-plan: <elapsed>: <stage>` to stderr as each stage starts,
  and repeats the current stage every fifteen seconds while it is still running.
  Stdout still carries only the JSON envelope, so callers that parse it are unaffected.

## Design decisions

- The slot-wait bound applies to every slotted index, the plan gates and the webster and weaver indexes included, not only the CLI.
  Those gates had the same unbounded wait.
  The scan is the documented fallback whenever the type load cannot answer, so the gate verdict degrades the same way it does on a failed load.
- The issue asked to bound or cache the slow check.
  Bounding was chosen: the time went to waiting for a slot, and caching the type load would not shorten that wait.
- Only the validate-plan verb gets a reporter, and it is built only outside a test binary.
  In-process tests drive the verb through `clihelp.Execute`, which merges stdout and stderr into one buffer that they parse as one envelope.
  A test slowed past the quiet period would otherwise get stage lines in that buffer.
  The other `NewSlottedIndex` callers pass a nil `Progress`.
- The cause was found by reading the code, not by profiling under load, so this description gives no before-and-after timings.

## Tests

- `TestGlyphChain_CallerCoverage` gains a row in which another holder keeps the only gate slot and the slot-wait bound is 20ms.
  The validation returns with the same scan findings as the unusable-gate row, names the slot wait as a stage, and leaves no wait record.
  On the merge base the loader has no bound, so that wait never ends.
- `TestValidatePlanCmd_NamesItsStagesOnStderrPastTheQuietPeriod` runs validate-plan on a frozen clock.
  Inside the quiet period stderr stays empty.
  Past it, stderr names each stage in order.
  In both rows stdout holds the ok envelope.

## Merge danger

**Door:** two-way
**Blast radius:** loom
