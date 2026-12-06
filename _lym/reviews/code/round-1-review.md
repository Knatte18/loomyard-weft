---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/machineusage.go#knownHubAccountDirs
    summary: The knownHubAccountDirs doc and the file header still say every recorded hub's directory is read, which no longer holds inside an area.
    fix: "In internal/shuttleengine/claudeengine/machineusage.go, add a line to the knownHubAccountDirs doc comment (lines 103-104), after its first sentence: `// Inside an area it returns only the told worktree's own.` In the file header (lines 1-3), change `and every hub's per-hub block still counts beside the machine-wide one.` to `and every hub's per-hub block still counts beside the machine-wide one, inside an area only the own hub's.` Change no code."
---

The diff makes the change the board entry asks for.
Inside an area, `recordedHubAccountDirs` returns no directories before it opens the machine's hub record.
`accountUsage` then reads only the machine-wide records and the told worktree's own account directory.
That directory sits under the hub root, which the area's `Ruleset` grants writable (`internal/areaengine/ruleset.go`), so no new grant is needed.
The skip is the narrower of the two options the entry offers.

The inside test changed from `records.Inside` to `areaConfigDir(defaultAreaAccount)`.
In production both answers come from `areaengine.HostProc().Self()`: `hubregistry.Open` at `hubregistry.go:94` and `EngineConfigDir` at `env.go:150`.
Both `Claude` constructors set `areaDir`, so `c.areaDir == nil` happens only in test engines, where it reads as outside, as the old `/proc` answer did.
The one new error, an unusable area-directory variable inside an area, is one `accountLaunch` already raises on the same launch path.
Outside an area the loop runs `IsAreaHub` on every hub, as the old `!records.Inside` branch always did there, and the error text is unchanged.

The new subtest is a row of the existing `TestClaude_UsageIsMachineWide`, and it uses literal expectations.
It fails on the old code, which read `Inside` from the test process's `/proc` and so read the other hub's block.
The `Root-Cause:` trailer names the defect the diff removes.
The summary's two-way door and `claudeengine` blast radius fit a change that alters no record format and no setting.

### [LOW] Docs still say every recorded hub is read

**Location:** `internal/shuttleengine/claudeengine/machineusage.go#knownHubAccountDirs`

**Issue:** The `knownHubAccountDirs` doc says it returns the account directory of every hub the machine's hub record names, plus the own one.
The file header says every hub's per-hub block still counts.
Inside an area, the new early return in `recordedHubAccountDirs` (lines 122-125) leaves only the own directory, so both texts overstate what an area session reads.
The diff updated the `accountUsage` doc, the `recordedHubAccountDirs` doc and the package doc, but not these two.

## Rejected

- The error prefix "resolve the area's Claude config directory" on a usage read (code-correctness lens, noted only): the wrapped cause and its way forward reach the caller, and `accountLaunch` raises the same error on the same path.
