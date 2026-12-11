# A drift capture waiting for a gate slot reads as active

`driftengine.Active` reports whether a capture or a compare is running or queued for a slot.
It probed only the capture lock and the compare marker.
A capture takes its gate slot before the capture lock, so a capture queued behind a busy slot pool held nothing and read as idle.
The run loop reads `Active` to decide that a step is not idle, so a Drift step whose capture waited for a slot could be killed by the step idle timeout.

## Change

- A new path, `Paths.CaptureMarker` (`.lym/drift/capture-marker.lock`), is the capture marker.
- `RunCapture` and `CaptureCurrent` take it before they wait for their gate slot and hold it until they end.
  A command holding the retired `{skip_file}` placeholder is still refused before the marker is taken.
- `Active` probes the capture marker as well as the capture lock and the compare marker.
- The package doc no longer says every capture and compare takes its slot before any lock, which the compare contradicted.
  It now says each run holds its marker from before its slot wait, and that a capture takes its slot before the capture lock.

## Design decisions

- The capture marker is taken as a shared lock, unlike the compare marker.
  Several current captures can queue at once, and each must hold the marker without refusing the others.
  `ProbeLock` takes the lock exclusive, so it reads held while any capture holds it shared.
- The marker is taken with a blocking shared acquire.
  The only exclusive holder is a probe, which releases at once, so the wait is never long and needs no retry bound.
- The capture lock keeps its meaning: `StartCapture`, `lym drift defer` and the waits that follow a running capture still probe it alone.
  A queued capture holds no capture lock, so a capture lock holder still always holds its slot.

## Tests

The existing slot-wait subtests of `TestRunCapture` and `TestCaptureCurrent` now assert that `Active` reads true while the capture waits for its slot.
The `TestRunCapture` subtest also asserts that `Active` reads false once the capture ends.
Both assertions fail on the code before this change.

## Merge danger

**Door:** two-way
**Blast radius:** drift
