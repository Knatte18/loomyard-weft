# Drift capture holds a marker while it waits for its gate slot

`driftengine.Active` is documented to report whether a capture or a compare is running or queued for a slot,
but it probed only the capture lock and the compare marker.
A capture takes its gate slot before the capture lock, so a capture waiting behind a busy slot pool held nothing and read as idle.
The run loop's activity reading in `internal/loomcli/looparm.go` relies on `Active`,
so a Drift step whose capture was queued for a slot showed no activity and could be killed by the step idle timeout.

A capture now holds a capture marker of its own from before its slot wait until it ends, as a compare already does with its marker.

- `Paths` gains `CaptureMarker`, at `capture-marker.lock` in the ephemeral directory beside `capture.lock`.
- `RunCapture` and `CaptureCurrent` take the marker right before `acquireSlot` and release it on return.
  A command still holding the `{skip_file}` placeholder is refused before the marker is taken.
- `Active` probes the capture marker, the capture lock and the compare marker.
- The package doc in `doc.go` claimed every capture and compare takes its slot before any lock, which the compare contradicted.
  It now states that each run holds its marker from before its slot wait,
  and that only a capture takes its slot before the capture lock.
- The comment on the run loop's activity reading names the capture marker.

## Design decisions

- The marker is taken with `lock.AcquireReadLock`, a shared lock, so concurrent captures (a main capture and a current capture) each hold it without blocking one another.
  `ProbeLock` takes it exclusive only for an instant, so the shared acquire waits for it with no bound.
- The marker is a separate file from the capture lock, so the slot-before-lock ordering stays as it was:
  a capture waiting for a slot still holds no capture lock and writes no record, and a capture lock holder always holds its slot.

## Tests

`TestRunCapture` and `TestCaptureCurrent` now check that `Active` reports true while the capture waits for its only slot.
`TestRunCapture` also checks that it reports false once the capture ends.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli

A wrong `Active`, such as a capture marker that stays held, makes the run loop's step idle timeout in `internal/loomcli` see activity forever,
so a wedged Drift step is never killed for idleness.
