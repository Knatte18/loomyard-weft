```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it**

1. **Inside an area, no other hub's per-hub usage record is read, and so no `.lock` file opens there.** This is the fixed bug.
   - Pinned by `TestClaude_UsageIsMachineWide/InsideAnAreaOnlyTheOwnHubsPerHubRecordIsRead` (`internal/shuttleengine/claudeengine/machineusage_test.go:138-158`).
   - The test puts the engine inside an area through `engine.areaDir`. It seeds a block for account 1 in another recorded hub and asserts the block is zero (line 152).
   - On the old code the test fails. The old code took "inside" from `hubregistry.Open`'s real `/proc` check. In the test process that reads false, so the old code ran `IsAreaHub`, kept the non-area other hub and read its block.
   - The block merge (`machineusage.go:44-52`) and the first-reading take (`takeHubReading`, `newestHubReading`) both get their directories from the one `knownHubAccountDirs` list. A regression that let other hubs back into that list would therefore fail this assertion. A second test is not needed.
2. **Inside an area, the told worktree's own account directory is still read.** This is the other half of the board entry's "machine-wide and own account directory".
   - Pinned by the same subtest's account-2 assertion (line 155). It uses the literal `now.Add(time.Hour)` and `ownAccountDir` from `verbsEngine`.
3. **Outside an area, the result is unchanged: non-area recorded hubs are read and area hubs are left out.**
   - Pinned for the read side by `ABlockStillAheadInAnyHubsPerHubRecordReadsAsABlock` (lines 115-136) and `TheFirstReadTakesTheNewestPerHubReadingOnce` (lines 160-189). Both run with `areaDir = nil`, which reads as outside.
   - The area-hub skip outside an area runs the same code as before the diff. It is not a new or fixed behaviour, so a missing test for it is not a finding under this lens.
4. **The error path when `areaConfigDir` fails.** This is a single refusal branch, not data loss or a corrupted record. A missing test is not a finding.

**Test economy**

- The new case is a subtest row inside the existing broad `TestClaude_UsageIsMachineWide`. It does not repeat any sibling's coverage: no other subtest runs inside an area.
- It runs in parallel, takes its expected values from literals, and does not compute them the way the code under test does.

**Findings:** none.

I made no tool calls and created no throwaway repositories.
