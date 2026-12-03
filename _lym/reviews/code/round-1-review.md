---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md#Merge danger
    summary: "The blast radius names only the orch, but the sweep change spares the named directory for every resumed shuttle start, not just the orch's."
    fix: "In `_lym/landing/summary.md`, `## Merge danger`, replace the line `**Blast radius:** orch` with `**Blast radius:** shuttle`. `Runner.start` now passes `spec.ResumeRunDir` to the sweep for every resume: crash resume (`internal/shuttleengine/crashresume.go:75`), relaunch (`relaunch.go:49`), account relaunch (`accountrelaunch.go:339`), the sampler session (`internal/loomshed/samplersession.go:221`) and the PR session (`internal/landingshed/prsession.go:80`)."
    origin: handler
  - id: F2
    severity: LOW
    class: decision
    location: internal/shuttleengine/rundir.go#sweepOrphans
    summary: "Only the resuming start's own sweep keeps the orch's recorded run directory, so any other start's sweep can remove it earlier, for example after `lym orch stop` removes the strand while the run still reads running."
    fix: "Choose one of two options. (a) Accept the gap: when the directory is gone, the resume picks an account afresh, as it did before this diff, and `resumeConfigDir`'s write recreates a stub record that Prepare reads back. (b) Build a keep that lasts until the resume, for example by having `stopOrch` (`internal/orchcli/stop.go`) mark the orch run's record as stopped and interrupted through shuttle, so the existing stopped-and-resumable keep in `sweepOrphans` (`rundir.go`, the `runOutcomeStopped` branch) spares it. Unverified: whether anything already sets the orch run's outcome when `lym orch stop` removes its strand, and which other starts share the orch worktree's run root. I did not read the orch run's `run.json` writers past `Runner.launch`."
    origin: handler
---

### [LOW] Blast radius understates what the sweep change reaches

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The `**Blast radius:**` line says `orch`.
The sweep change in `internal/shuttleengine/run.go:676` and `rundir.go:413` applies to every start whose spec carries `ResumeRunDir`, and five shuttle resume paths outside the orch set it.
The change is correct for them too, since each later reads that directory or sets it aside.
Even so, a regression in the keep would reach every resumed shuttle run, not only the orch.

### [LOW] Other starts' sweeps can still remove the orch's recorded run directory

**Location:** `internal/shuttleengine/rundir.go#sweepOrphans`

**Issue:** `sweepOrphansOpportunistic` passes the keep only from the start that resumes.
Every other start in the worktree sweeps with an empty keep.
`lym orch stop` removes the orch strand (`internal/orchcli/stop.go#stopOrch`), and the orch's `run.json` then reads `running` with no strand.
`sweepOrphans` spares only a `stopped` run that is resumable, so once the run passes the age guard, any other start removes its directory before the next `lym beam start` resumes the session.
A reboot and a dead strand do not hit this, because reed keeps the strand listed, and neither does `relaunchStrand`, whose resume runs the sweep itself.
The board entry asks for F1's fix, which is the sweep that runs before Prepare, and the diff makes that fix.
This wider gap falls back to the behaviour from before the diff rather than breaking anything, so it is a call for the parent, not a defect in the diff.

## Rejected

- lens:code-correctness F1, a corrupt account record that fails the orch start: rejected. Every shuttle resume that names a run directory refuses an unreadable record the same way, by the engine's own contract. lym writes that record atomically through `internal/state`, so the state the finding needs is none lym produces.
- Handler check of the `two-way` door against the new `run_dir` state key: rejected as a finding. The key is additive and optional on read, and PATTERN-tolerant-records keeps unknown keys on rewrite. An older binary therefore neither refuses nor drops it, and a revert leaves the state readable.
