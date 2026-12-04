---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "role-autonomy.md now has full leave a parked entry waiting (line 147). Under `### Releasing every other note` it skips a note or draft task whose list entry carries `parked` (lines 194-195), keeps a note whose wait leads to a parked entry (line 200), and has a project with a parked draft member wait (line 231). `parked` in the listing is inherited from the project, so the skip also covers a member of a parked project."
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: "TestFabricReplay has the row ParkOnlyTheCommitChangedLandsOnOrigin. Without the parked row in replayFields, entrymerge.Table.Changed finds no changed field, Change returns origin's empty park, and the row's check on got[\"a\"].Parked fails."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
    answer: "TestDobbyTasks_ReadsDependenciesAndParent gives the released entry a park and asserts released.Parked against the literal reason. Dropping the parks.Of line in DobbyTasks fails that assertion."
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: scope
    location: internal/boardengine/park.go#Parks.Of
    summary: "The parent ruled F2 in scope, but Parks.Of still returns no park for a front task under a parked project. Any session can therefore release such a task and dobby can start it, while the goal says no member of a parked project is released and dobby starts no run for one."
    fix: "In internal/boardengine/park.go, delete the `if current.Front { return \"\", \"\" }` branch of `Parks.Of` and the doc-comment sentence starting \"A front task stands under its own park alone\". Delete the matching sentence, \"A front task stands under its own park alone.\", from the `# Park` section of internal/boardengine/doc.go. In internal/dobbyengine/doc.go line 96, drop \", a front task standing under its own alone\". In internal/boardengine/park_test.go, make the `TestParkGuards` row \"the operator releases a parked project's front task\" a refusal row with refusal `task \\\"front-fix\\\" belongs to project \\\"area\\\", which is parked: waits for a kernel`. Change the `front-fix` want in `TestListTasksBrief_CarriesPark` to `{\"waits for a kernel\", \"area\"}`. Update the docs that describe the exemption: the `newParkBoard`, `TestParkGuards` and `TestListTasksBrief_CarriesPark` doc comments in park_test.go, and the front-task sentence in _lym/landing/summary.md under `## What changes`. A consequence the fixer should know: internal/fronttask/fronttask.go:210 releases a filed front task through `board.SetStatus` (internal/fronttask/hub.go:48). Under a parked project that release is now refused, and the filer returns `front task <slug>: release the entry: ...` with the task left draft. Unverified: how each caller of the fronttask filer surfaces that error. I did not read those callers."
---

### [MEDIUM] A front task under a parked project still stands under no park

**Location:** `internal/boardengine/park.go#Parks.Of`
**Issue:** The prior round's F2 was ruled in scope by the parent: the task's record already asks that no member of a parked project be released or run.
This round's changes leave `Parks.Of` unchanged.
It still returns `"", ""` for any front task without a park of its own, so `checkParkedReleases` lets the task's release through.
`DobbyTasks` likewise reads no park for it, and `heldByEntry` does not hold it.
`TestParkGuards` and `TestListTasksBrief_CarriesPark` still pin the exemption.
I carry it as `scope`, since the ruling takes it out of `decision`.

## Rejected

- The release pass in `contracts/orchrole/role-autonomy.md` keys its skip on the `lym board list` entry's `parked`.
  `ListTasksBrief` fills that field from `Parks.Of`, so a member of a parked project carries it too.
  The contract therefore covers inherited parks without naming projects separately.
- The project-release bullet's claim that a project with a parked draft member waits because the write is refused holds.
  `SetStatusReleasingProject` releases every draft member in one write, and `checkParkedReleases` refuses the whole write on the first member under a park.
- The change description says a replayed commit runs no park check and lands as a field merge, and that holds.
  `FabricReplay` merges through `replayFields` and never enters `boardCriticalSectionRollingBack`, where `checkParkedReleases` runs.
- `plugins/ly/skills/board/SKILL.md` describes `parked`, `parked_by` and the `--text` suffixes the way `ListTasksBrief` and `RenderCompact` produce them.
