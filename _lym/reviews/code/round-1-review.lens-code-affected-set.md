```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find everything that calls, reads or asserts it, and report any member the diff leaves wrong.

**Change 1: `ProcessAlive` asks `proc.IsRunning` instead of `proc.IsAlive` (`internal/parentlock/store.go:94-100`), so a zombie now reads as dead.**
- Callers that pass `ProcessAlive` itself, or reach it as the nil default:
  - `Store.alive` (`store.go:119-124`)
  - `landingqueue.Store.alive` (`internal/landingqueue/queue.go:216-222`)
  - `fabricengine.recordNamesLiveHolder` (`moverecord.go:73-75`)
  - `fabriccli/anchordeps.go:79`
  - `pairteardown/skip.go:198` and `tendercli/deps.go:123` (pause records)
  - `loomcli/landingdeps.go:908`, `loomcli/reviewstatus.go:233-234` and `loomcli/looparm.go:241`
  - `battencli/wire.go:656`
  - `orchcli/watch.go:300`
  - `hibernatecli/deps.go:115`
  
  None of these needs a zombie to read as live. Each judges a record written by another lym process, and a zombie has already exited. Covered.
- Docs that describe this liveness:
  - The `landingqueue` `Alive` field comment (`queue.go:118`) says "nil judges by the pid and start time of a running process". With this change that wording is accurate. Covered.
  - `parentlock/doc.go:3` ("valid exactly while its owner process lives") and `docs/overview.md:419` ("valid while its owner process lives") use the general word and stay true. Covered.
  - `internal/proc/doc.go:14-15` already defines `IsAlive` against `IsRunning` by the zombie case. Covered.
  - `internal/runproc/doc.go:41` already counts a zombie as gone, so the two packages now agree. Covered.
- Tests:
  - The `parentlock` store tests use the `fakeProcesses` table, not the real liveness check, so the change does not affect them (`store_test.go:25-56`). Covered.
  - `acquire_test.go:326,342` call `ReadWait(path, ProcessAlive)` with dead or own-process writers. The own process is running, so both still hold. Covered.
  - The new `processalive_linux_test.go` pins the zombie case through `ProcessAlive`. This is different from `proc`'s `TestIsRunning` (`proc_linux_test.go:490-524`), which checks `IsRunning` and never goes through the start-time comparison. Covered.
- PATTERN rules: the directive declares no PATTERN changes, so nothing has to land. No pattern background file describes `ProcessAlive`'s signal-0 behaviour, so none goes stale. Covered.
- Commit messages and departures: commit 48f5db7d1 carries a `Root-Cause:` trailer that names the defect the diff removes (a signal-0 liveness check that a zombie passes). The range has no `Pattern-Departure:` or `Loosened-Check:` trailer, and nothing in the diff needs one. Covered.
- Stencils: the diff touches none, so the stencil-wording check does not apply.

**Change 2: the Liveness section of `internal/parentlock/doc.go` and the `ProcessAlive` doc comment now say an unreaped owner is not alive.**
- Readers: the `landingqueue` doc wording and `docs/overview.md:419` agree with it, as above. Covered.

**Change 3: the new `internal/parentlock/processalive_linux_test.go`.**
- It is tier 1, which fits because it spawns a process (`pattern/PATTERN-test-speed.md`: tier0 "spawns nothing"). It opens with `tiergate.Require` and calls `t.Parallel`. The `_linux` file name keeps it to the one OS where the zombie case exists. Its build constraint names no tier tag. The package's `TestMain` uses `tmuxkit.Main` (`store_test.go:21-23`). Covered.

Findings: none.

Tool calls:
1. grep of `PATTERN.md`, `pattern/`, `docs/`, the stencils and the package `doc.go` files for `ProcessAlive`, zombie and unreaped, plus a grep of the caller packages for `IsAlive`. My context did not show which docs and rule files describe this liveness.
2. grep of the caller packages and docs for liveness wording, plus reads of `landingqueue/queue.go:210-225` and `fabricengine/moverecord.go:65-78`. My context had the call lines but not the doc comments around them.

I created no throwaway repositories.
