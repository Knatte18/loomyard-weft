```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or fixes that is critical or broke before, I looked for the test that would fail if it broke, and checked whether any narrow test the diff adds should be merged into a broad one.

**Per critical behaviour: the test that pins it, or none**

1. **One `AreaJudge` answers every hub from a single reading of the processes.** This is the bug fixed at the `areaengine` level. Pinned by `TestProcScopeHoldsProcess/AreaJudge_JudgesEveryHubByOneReadingOfTheProcesses` (`internal/areaengine/inside_test.go:213-231`): a process added after the judge's first reading is not seen by it, and a fresh judge does see it.
2. **`AreaJudge.IsAreaHub` gives the same answers as the former `Proc.IsAreaHub`.** Covered by the `IsAreaHub_*` rows and `IsAreaHub_AreaFileAndUnreadableSwitchCountsAsOn` (`inside_test.go:173-245`). These now go through the one-shot wrapper, so they exercise the judge's code path.
3. **The production area check gives the same off/on answers.** Covered by `TestAreaOff` (`internal/hubregistry/area_test.go:150-200`) through the rewritten `export_test.go` `AreaOff`, which calls `areaCheck(proc)`.
4. **One read or write of the records judges every hub with one check, so it scans the processes at most once.** Covers `Live`, `Record`, `RecordArea` and `AreaHubs` sharing one `r.AreaOff()` per pass. This is the regression the commit's `Root-Cause` names. Pinned by **none**. Every stub (`areaRecords`, `hostRecords`, `fixedAreaCheck`, and the ones in `machinecli`, `slackcli` and `cmd/lym`) returns a fresh fixed-answer check and counts neither checks nor scans. If `areaCheck` went back to making a judge per hub, or `Live` called `r.AreaOff()` inside its loop, no test would fail.
5. **The `findAreaHub` ancestor walk uses one judge.** Same fix, at `internal/areacli/hub.go:79`. Pinned by **none**, for the same reason.
6. **`recordedHubAccountDirs` leaves out area hubs by the `Area` mark.** Covered indirectly. Being equivalent to the old judgement depends on `Live` dropping machine-record entries of area hubs, which `TestAreaHubsInLiveLookupAndFind/AnAreaHubTheRegistryLacksIsLeftOutWithoutABoltRead` pins, and on registry entries being marked `Area`, which `FindAnswersTheAreaEntryOverTheMachineEntry` pins. `machineusage_test.go` has no outside-area row for an area hub, but given those two tests that gap is no finding.

**Narrow tests added:** the one new case is a row inside the broad `TestProcScopeHoldsProcess`, so there is no merge finding.

**Findings**

- **severity:** MEDIUM
  **class:** design
  **location:** `internal/hubregistry/hubregistry.go` (`Live`, `Record`, `RecordArea`, `areaCheck`) and `internal/areacli/hub.go:79`
  **summary:** No test pins the fixed behaviour, one check per pass and so at most one process scan however many hubs the pass judges. A return to one judge per hub would not be caught. The `areaengine` row pins only that a judge reuses its reading, not that `hubregistry` or `findAreaHub` share one judge across a pass.
  **evidence:** the stubs in `area_test.go:26-34`, `hubregistry_test.go:43-46` and `creelcli/hubdirectory_test.go:68-73` each answer a fixed value and record no calls. `export_test.go` `AreaOff` builds a new check per call. `inside_test.go:213-231` exercises only a hand-built judge.
  **fix:** add one row in `TestAreaHubsInLiveLookupAndFind`, or the records test that covers `Live`, whose `AreaOff` stub counts how many checks one `Live`, `Record` or `RecordArea` call asks for over several stale entries and expects exactly 1. Alternatively, build `Records` over a `prockit` root through a test seam and count the scans.

Tool calls:
- grep of `internal/shuttleengine/claudeengine/machineusage_test.go` for area cases: the manifest had not read that file's tests, which I needed to decide whether the area-mark change in `recordedHubAccountDirs` is pinned.

No throwaway repositories were created.
