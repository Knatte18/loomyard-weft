---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/looparm.go:223
    summary: the agentActivityFor doc lists the drift activity sources as a held capture lock or compare marker, and now omits the capture marker that Active also probes for a capture queued for its slot
    fix: "In the doc comment of agentActivityFor at internal/loomcli/looparm.go:223, replace the item \"a held drift capture lock or compare marker\" with \"a held drift capture marker, capture lock or compare marker\", keeping the rest of the line as it is."
---

The diff makes the change the board entry asks for.
`RunCapture` and `CaptureCurrent` take a shared capture marker before their slot wait and release it by defer on every return path.
`Active` probes the marker first, and the package doc no longer claims every capture and compare takes its slot before any lock.

### [LOW] agentActivityFor's doc omits the capture marker

**Location:** `internal/loomcli/looparm.go:223`
**Issue:** The doc comment of the sole caller of `driftengine.Active` lists what reads as activity: "a held drift capture lock or compare marker".
After this diff, `Active` at `internal/driftengine/spawn.go` also reads a held capture marker, which is what a capture queued for its gate slot holds.
The behaviour is right; the list is stale.

## Focus settled

- Shared marker against `ProbeLock`: `ProbeLock` takes the marker exclusive without blocking and releases it at once, and gofrs/flock uses `flock(2)` on Unix, per open file description.
  A capture's blocking shared acquire therefore waits at most for one probe's instant, and an in-process probe still conflicts with a shared holder.
  Every error after the marker is taken (slot refusal, ctx end, lock refusal, `Check` refusal) returns through the deferred release; an `InheritedSlot` run holds the marker through its run and releases it at return.
  Not a defect.
- `Active` and the other readers: `Active` now meets the goal.
  `StartCapture`, `baseline.go`, `awaitCaptureEnd`, `readStatus` and `verbStatus` keep reading the capture lock alone, whose meaning is unchanged, and the goal scopes the fix to `Active`.
  The marker is shared by current captures too, so moving those readers onto it would refuse a main capture while a check runs.
  In scope as left; the one doc the change made stale is F1.
- Docs: `doc.go`, `capture.go` and `paths.go` state marker before slot, and slot before capture lock, for both captures, and marker before slot for the compare, which matches `compare.go`.
  The `{skip_file}` refusal still precedes the marker in both captures, as the docs say.
- Tests: in `TestCaptureCurrent` the inside-gate capture has returned and the gate lease is no drift lock, so `Active` reads true only through the marker.
  In `TestRunCapture` the capture lock is asserted free just before `Active` is asserted true.
  The assertions extend the existing slot-wait subtests rather than adding tests.
- Commit `370684f6f`: its `Root-Cause:` trailer names the defect the diff removes, no marker during the slot wait and `Active` probing only the capture lock and compare marker.

## Rejected

- `config_test.go`'s ephemeral-path map leaves out `CaptureMarker`: a missing test for one case is no finding under the rubric.
- `reviewstatus_test.go`'s activity table has no row for a held capture marker: the engine tests cover the marker, and a missing case is no finding.
- `Active` can read true for the instant another reader's probe holds the marker: every lock `Active` probes already has this, and a false active reading only delays the idle timer.
