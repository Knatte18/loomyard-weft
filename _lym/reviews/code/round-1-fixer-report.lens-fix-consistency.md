```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set through the fix-consistency lens, looking for twin text left stale and conventions the edits departed from.

**Findings**

1. LOW, `internal/dobbyengine/loop.go`, the `HubSlots` seam doc's second line and the `hubRead` field doc.
   - Both edited lines now run past the 120-character limit that the prose rule sets for comment text.
   - The `HubSlots` line reads "It is read only when a start or a parked run's resume is about to go ahead; a nil HubSlots caps nothing beyond beam.max_runs." That is about 125 characters.
   - The `hubRead` line reads "hubRead is the failure episode of the read of the hub's runs in flight, shared by the start step and the resume of parked runs." That is about 127 characters.
   - Each has an internal break point, the semicolon in the first and the comma before "shared" in the second.
   - Evidence: the fixer's replacement text as written in the two edits.

2. LOW, `internal/dobbyengine/doc.go`, the lines after the edited one.
   - The edited line now says the resume of parked runs reads the hub.
   - Two sibling lines still describe the hub cap as a start-only concern.
   - "A hub read that fails holds the tick's starts and is logged once per episode." The resume also stops on a failed read, and `parked.go:156` logs "the dobby resumes no parked run".
   - "The first start held in an episode logs the count, and the first let through after it logs the resume." The shared `hubCapHeld` episode flag and the shared `hubCapHolds` log lines now cover a held resume too.
   - Evidence: `doc.go` lines 102-103 as read, against `parked.go:152-164`.

3. LOW, `_lym/landing/summary.md`, the "Tests" bullet for `TestParkedRuns`.
   - It still lists "a resume takes a slot under `beam.hub_max_runs` and waits once the hub is full" as its own case.
   - The fix merged that subtest into "with more parked runs ready than free slots under either cap only as many as are free resume", as a row of one table.
   - The bullet describes the behaviour correctly, but it no longer matches a subtest name. Treat it as optional.
   - Evidence: the merged subtest in `parked_test.go` against the summary line.

No other twin was left behind. I found no stale "once per tick" wording elsewhere in what I read, and the `hubCapHolds` doc edit leaves its log lines as `starts_test.go` pins them.

**Tool calls:** none. My context already held every file I checked.
