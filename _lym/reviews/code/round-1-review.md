---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/gatecli/targetpath.go#withRerootedTargets
    summary: The reroot stderr line names every typed target as naming nothing, also one that exists in the tier's dir and stays as typed
    fix: "In withRerootedTargets, after computing targets, collect two slices over the indices j where inv.targets[j] != targets[j]: typed (inv.targets[j]) and read (targets[j]). Render those two slices, not inv.targets and targets, in the printLine call, so the line names only the targets it changed. Keep the in-place assignment run.invocations[i].targets = targets as it is. The assertion in TestGateTest_UnsetDirFollowsTheAnchor (one target, all changed) stays true; optionally add a two-target row, one existing in the run dir, to a test that captures the line."
    origin: lens:code-correctness
  - id: F2
    severity: NIT
    class: design
    location: internal/gatecli/only.go:94
    summary: A marked-scope call rereads root-typed targets without a stderr line, and narrowedLine then names the reread forms rather than what the caller typed
    fix: "In markedScope, keep the typed list before the reassignment (typed := request.targets), and when !slices.Equal(typed, request.targets) print one line on request.stderr in the same wording withRerootedTargets uses, naming the guard module dir (dir) and only the targets that changed. Leave narrowedLine reading the reread forms, which are what the scan matched."
    origin: lens:code-correctness
---

### [LOW] Reroot line calls an existing target "names nothing"

**Location:** `internal/gatecli/targetpath.go:28-29`

**Issue:** `withRerootedTargets` prints `renderTargetList(inv.targets, ...)` and `renderTargetList(targets, ...)` whole whenever any target changed.
With `./handlers ./services/api/x` in a run dir of `services/api`, `rerootTarget` keeps `./handlers` because it exists there (`targetpath.go:58-60`).
The line still says `./handlers ./services/api/x names nothing` and lists `./handlers` among the paths read from the worktree root.
An agent that reads the line is told a valid target named nothing.

### [NIT] Marked scope rereads targets silently

**Location:** `internal/gatecli/only.go:94`

**Issue:** `withRerootedTargets` skips runs of form `scopeMarked` (`targetpath.go:21`), and `markedScope` prints no line of its own when it rereads the targets.
`narrowedLine` (`only.go:120-121,138`) then names `./held` where the caller typed `./sub/held`.
The new `stepsdoc.go` line says the path is read "as for a listed run", and `doc.go` gives a listed run a stderr line, so the two paths report the same rule differently.

## Rejected

- lens:code-scope F1 (reproduction runs over tier0, which sets no `dir`): the Goal's reproduction is an Idea line, not a requirement. The new stderr assertion shows tier0's run dir resolves to `backend` (`inv.dir`), and `withRerootedTargets` reads only `inv.dir`, so a tier with an explicit `dir` takes the same path. `TestTargetsIn` pins the `services/api` case from the Goal directly.

## Holistic notes

- The fix matches the Goal. The failing call needed `./services/api` read as `.` in the tier's dir; `TestTargetsIn` row `RunDirFromRoot` pins that. The `Root-Cause:` trailer names the defect, verbatim targets reaching a command that runs in the tier's dir, and the diff removes it through the post-plan pass.
- Rerooting runs once per path. Listed runs are rerooted in `runTest` after `planTierRuns`, before the green record, budget, farm and run read `invocations`. The marked scope and the `--guards` importer vet each reroot their own copy from the typed form. The refusal in `planTierRuns`, `tierSite` and `tmuxTierRefusal` keep the typed form for labels and counts.
- `withRerootedTargets` writes through `run.invocations`, which shares its backing array with `plan[i]`. `scopeInvocations` builds a fresh slice per tier, and the code replaces the field, so `request.targets` and other tiers stay untouched.
- The `./...`, `...`, bare word, `../x`, in-both, Windows separator and rel `.` cases from the focus all come back correct (see the correctness lens report).
- The integration case fails without the fix: tier0 would get `./backend/pkg`, and the test asserts `./pkg`. Test economy holds: the integration case extends an existing test, and `TestTargetsIn` is one table test. `TestMarkedScope_TakesATargetFromTheWorktreeRoot` has no existing `markedScope` test to join.
- Both research lines are updated together, as PATTERN-research-preamble asks. No PATTERN changes were declared. The `-C` help, `doc.go` and `stepsdoc.go` agree with the code.
- `## Merge danger` says two-way, blast radius gate. The diff changes no record format or setting meaning, deletes no data and pushes nothing, so both hold.
