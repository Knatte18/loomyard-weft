```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's goal points and checked every goal point for a change that builds it.

**Decisions.** This is a decision record alone. Its `## Goal` holds the board entry, and the record has no `Added after Discussion` entries.

- **G1:** Inside an area, read usage only from the machine-wide account directory and the area hub's own account directory, never another hub's.
- **G2:** Choose the narrower change: skip every other hub's directory, or read without a lock file.
- **G3:** Keep the outside-area behaviour as it is.
- **G4:** Delivers: `lym beam start` inside an area gets past the account usage read, with no new grant in the area contract.

**Changes and what they trace to:**

- **C1:** The early return in `recordedHubAccountDirs` when `areaConfigDir(defaultAreaAccount)` reports inside (`internal/shuttleengine/claudeengine/machineusage.go:122-125`).
  - Traces to G1 and G2: the skip option is taken, and the narrower one.
  - It also serves G4.
  - `knownHubAccountDirs` still appends `c.worktree.AccountDir` (`machineusage.go:110-112`), so the own hub's directory and the machine-wide `machineDir` remain the only places read.
- **C2:** The `if !records.Inside` guard is removed, so the `IsAreaHub` skip now runs on every hub in the loop (`machineusage.go:139-146`).
  - Forced by C1, because inside an area the loop is no longer reached, so the guard could only ever be true.
  - It keeps G3: outside an area the old code took the same `IsAreaHub` branch, with the same error text (`machineusage.go:142`).
  - In production both inside tests come from `areaengine.HostProc().Self()`: `hubregistry.go:94-95` on the old side, `env.go:150` through `areaDir`, which both constructors set (`claudeengine.go:99,110`), on the new side.
- **C3:** Doc changes in `doc.go:94`, the `accountUsage` doc (`machineusage.go:17-18`) and the `recordedHubAccountDirs` doc (`machineusage.go:118-120`). Forced by C1, whose behaviour they now describe.
- **C4:** The test subtest `InsideAnAreaOnlyTheOwnHubsPerHubRecordIsRead` (`machineusage_test.go:138-158`). Forced by C1, as its regression row.

**Each decision and the changes that build it:**

- **G1:** C1. C2 keeps the loop correct; C3 documents it; C4 pins it.
- **G2:** C1 takes the skip, which is the narrower option. No lock-free read path is added.
- **G3:** C2 keeps outside-area behaviour and error text.
- **G4:** C1 removes the other-hub lock-file opens. The diff touches nothing under `internal/areaengine` (only the three `claudeengine` files in the diff stat), so no grant is added.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point is built. There is no `Pattern-Departure:` trailer in the range, and none is needed.

**Tool calls:** none.
