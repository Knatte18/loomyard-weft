```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Decisions** (from the board entry under `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** have the capture hold a marker of its own while it waits for its slot, as the compare does, so `Active` reports a queued capture (`_lym/discussion/decision-record.md`, Goal: "Fix in one line…", with the `Active` and looparm context before it).
- **G2:** correct the package doc at `internal/driftengine/doc.go:43-44`, which says every capture and compare takes its slot before any lock.

**Per change:**
- **C1:** `internal/driftengine/paths.go`. Adds the `CaptureMarker` field, its doc and its `NewPaths` entry at `.lym/drift/capture-marker.lock`. Traces to G1.
- **C2:** `internal/driftengine/capture.go`. Adds `holdCaptureMarker`, and `RunCapture` and `CaptureCurrent` now take the marker before `acquireSlot` and release it by defer. Traces to G1.
- **C3:** `internal/driftengine/spawn.go`. `Active` now probes `CaptureMarker` as well. Traces to G1, since a held marker that `Active` never reads would not fix the idle reading.
- **C4:** `internal/driftengine/doc.go`, the `# Capture` paragraph. It drops the "every capture and compare takes its slot before any lock" claim. It now says each run holds its marker from before its slot wait, that the capture marker is shared, and that a capture takes its slot before the capture lock. Traces to G2. The sentences about the marker are forced by C2.
- **C5:** `internal/driftengine/capture.go`. The file header and the doc comments of `RunCapture` and `CaptureCurrent` now name the marker and say the `{skip_file}` refusal comes before it. Forced by C2, which made the old wording stale.
- **C6:** `internal/driftengine/capture_test.go`. Adds `Active` assertions to the slot-wait subtests of `TestCaptureCurrent` and `TestRunCapture`, plus an after-end assertion, and renames the `TestRunCapture` subtest. Forced by C2 and C3, as tests of the traced behaviour.

**Per decision:**
- **G1:** built by C1, C2 and C3.
- **G2:** built by C4.

**Findings:** none. Every change traces to G1 or G2, or is forced by a traced change. Each goal point is built by at least one change. No commit carries a `Pattern-Departure:` trailer, and none is needed.

The other probes that read only the capture lock stay unchanged: `StartCapture`, `baseline.go`, `wait.go awaitCaptureEnd`, `driftcli readStatus` and `verbStatus`. The goal does not ask to change them; its fix is scoped to `Active` and the marker. Leaving them is not a missing scope item.

Tool calls: none. No throwaway repositories created.
