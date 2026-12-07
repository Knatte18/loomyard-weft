---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/detachspans.go#CallWaitsIn
    summary: Gate waits are keyed to the strand that started a detached run, not to each caller's own wait, so a joining strand's wait and every --wait call are never excluded, and a starter keeps its span while another strand renews the shared lease.
    fix: "Record each caller's own wait instead of the run's starter. In the front (internal/gatecli/detachfront.go), have every capped call, whether it starts or joins a run, write a per-call wait record under the run directory holding its strand, its start and, on return, its end; read those records in callSpan in place of request.Strand plus the shared lease, bounding a record with no end by the call's own deadline (f.deadline plus grace). Cover the `--wait` path the same way, or, if that path is left out, say so in the CallWaitsIn doc and in the change description as a bound. Then add rows to TestCallWaitsIn for a call that joined another strand's run and for a starter whose run another strand kept leasing."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-affected-set
    location: internal/gatecli/cardfixer.go#newStrandRig
    summary: The cold gate fixer's runner is not wired with the gate-wait reader, though fixer sessions run lym gate test calls, so their waits still count against their limit; the change description's claim that only loom and hub Webster sessions make long gate calls does not hold.
    fix: "In newStrandRig in internal/gatecli/cardfixer.go (package gatecli, so CallWaitsIn is visible), call runner.SetGateWaits(CallWaitsIn(location.AnchorPath())) after runner.SetPause(pauseGeom). The fixer await in internal/gatefixer/await.go also keeps its own deadline that leaves out only usage-limit waits (usageLimitWaited); give it the same exclusion through a reader carried on its Deps (Deps' fields unverified: read internal/gatefixer before editing). Then correct the Design decisions bullet in _lym/landing/summary.md that says only loom and Webster sessions make long gate calls."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/detachfront_test.go#TestWriteNewRun_RecordsTheCallersRole
    summary: No test pins that the front writes the caller's strand into request.json under the directory CallWaitsIn scans; TestCallWaitsIn writes Strand itself, so dropping it from writeNewRun leaves every test green while sessions time out again.
    fix: "In TestWriteNewRun_RecordsTheCallersRole, rename it to state it records the caller's role and strand, and add the assertion request.Strand == tt.strand beside the Role check. Better, set keyDir to detachKeyDir(anchor, verbTest, \"/work\", words) under a t.TempDir() anchor and assert CallWaitsIn(anchor)(tt.strand, from, to) returns one span for the new run, so the field and the directory agreement are pinned by one existing test. Unverified: that the test still fails once Strand is dropped from writeNewRun."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:45
    summary: The Merge danger door is two-way though the diff changes request.json, a record the detached runner and another binary's CallWaitsIn read, and changes what the shuttle run timeout setting counts.
    fix: "In _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/run.go:65
    summary: The new Runner field gateWaits has no comment, while every sibling field in the struct carries one.
    fix: "Above `gateWaits gateWaitReader` in the Runner struct in internal/shuttleengine/run.go, add the comment `// gateWaits reads the spans in which a run's session waited on a gate call of its own; nil, the default, reads none.` The file is on the file-length ratchet, so take one line back elsewhere in run.go to keep its count."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/loomcli/gatewaits.go#excludeGateWaits
    summary: No test fails if the loom or hub Webster runner loses its SetGateWaits call, which would restore the reported timeout.
    fix: "If an existing loom or Webster wiring test builds the runner over a hub fixture, add an assertion there that the runner reads gate waits; otherwise accept the gap, since a new hub-fixture test for one setter costs more than it guards. Unverified: whether such a wiring test exists; search internal/loomcli and internal/webstercli tests for wire( before choosing."
---

### [MEDIUM] Gate waits keyed to the run's starter, not the caller's wait

**Location:** `internal/gatecli/detachspans.go#CallWaitsIn`
**Issue:** `callSpan` counts a run for the strand named in its `request.json` alone, bounded by an exit or by the run's lease.
The lease is shared: `startOrJoin` renews it for any joining caller (`detachfront.go:606`), and `writeLease` keeps the latest deadline.
So a strand whose capped call joins another strand's run waits on a running gate call and gets no span;
a starter that stopped polling keeps its span open as long as another strand keeps joining, which contradicts the doc's claim that such a call stops counting once its lease lapses.
A `--wait` call, which `MayCap` never detaches (`gatecore/detach.go:45`), leaves no record and is never excluded, though agents are pointed at `--wait` for tmux-tier reproduce commands.
The board entry asks to leave time spent waiting on a running gate call out of the limit, without restricting it to calls the session's own strand started.
The common case, one strand polling its own run, is covered, so this is not blocking.

### [MEDIUM] Cold gate fixer sessions not wired

**Location:** `internal/gatecli/cardfixer.go#newStrandRig`
**Issue:** The fixer's runner gets `SetPause` and usage tracking but no `SetGateWaits`, and the fixer stencils tell fixer sessions to run `lym gate test`.
The fixer await in `internal/gatefixer/await.go` keeps a second deadline that leaves out only usage-limit waits.
The change description says only loom and hub Webster sessions make long gate calls in a task worktree, which the fixer stencils contradict.

### [MEDIUM] Front's strand write is untested

**Location:** `internal/gatecli/detachfront_test.go#TestWriteNewRun_RecordsTheCallersRole`
**Issue:** The test asserts only `request.Role`; `TestCallWaitsIn` hand-writes `Strand` and builds its own path.
The link the whole fix rests on, the front writing the strand under the directory the reader scans, has no test that would fail if it broke.

### [MEDIUM] Merge danger door called two-way

**Location:** `_lym/landing/summary.md:45`
**Issue:** The rubric makes a two-way call a finding when the diff changes a record format another binary reads or what a config setting means.
The diff adds `strand` to `request.json`, read by the detached runner and by `CallWaitsIn` in a loom or Webster process that may be another build than the gate front,
and it changes what the shuttle run timeout counts. The blast radius `shuttle` covers what breaks, run deadlines, and stands.

### [LOW] Runner field without a comment

**Location:** `internal/shuttleengine/run.go:65`
**Issue:** `gateWaits` sits gofmt-aligned under `pause`'s comment with none of its own, unlike every other `Runner` field.

### [LOW] Wiring untested

**Location:** `internal/loomcli/gatewaits.go#excludeGateWaits`
**Issue:** Deleting either hub runner's `SetGateWaits` call keeps every test green.

## Rejected

- Focus 1, pruning: `pruneOldRuns` removes only run directories older than 14 days whose runner is not live, and only on a new run's start, so the excluded total cannot drop under a run measured in hours; failed launches and supersedes shrink it by about a second at most.
- Focus 2, unbounded extension by a stuck or repeated call: a call with no exit ends at its lease, which only a polling call renews; a session that keeps polling a stuck run is waiting on it, which the board entry asks to exclude.
- Focus 5, strand and directory agreement: the front writes `LYM_STRAND_NAME`, which reed exports from the same strand name the run records, and both sides read `gateslot.WaitDir(anchor)/detach`; a forked session shares its parent's environment. A call into a plain worktree of the hub's repository resolves to the hub's anchor and is missed, which is rare for an agent and no finding.
- Focus 6, locking and cost: `gateWaitSpans` takes `recordMu` after `observePause` releases it; the per-tick glob reads a stat per run directory and skips ended runs before reading their request, which is acceptable at the Wait tick.
- Scope lens finding 1 and correctness lens finding 1 are merged into F1, one root cause.
- Scope lens finding 2 is merged into F2; the standalone `lym burler` runner and batten's task runner are left out, since loom's runner drives burler under a run and batten's runner there only stops dead arbiter strands.
