---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go#listUntrackedOrWarn
    summary: a local tier run whose listing before the run fails prints the not-checked warning to stderr and the lym log only, never to the run's result log, while a listing that fails after the run does reach that log
    fix: "Make listUntrackedOrWarn return the warning line as a third value, empty when the listing succeeds, and have each of its callers' callers prepend that line plus a newline to the attempt's result.log once the attempt returns: runTier in internal/gatecli/tierrun.go (around the runTierChecked call), and the three callers of execution.untrackedFiles at internal/gatecli/farmroute.go:757, internal/gatecli/run.go:689 and internal/gatecli/budget.go:404, with execution.untrackedFiles passing the line through. Keep the executor interface (internal/gatecli/executor.go:15) and runTierChecked's signature as they are. Unverified: that every result those callers prepend to is the one whose log the tier's saved run log is written from; read each caller's result flow before editing."
---

The diff keeps every farm mode's git off tenter's freeze verb through one process-wide switch, `gitexec.SkipFreeze`, which `runFarm` sets before it dispatches.
The `farm commands` process is a re-exec through `RunInit`, so it runs `runFarm` again and skips the verb too.
Callers outside the farm keep the freeze, since the new check in `gitCommandLine` only adds a condition.
`gaterun.UntrackedFiles` and `StrayLine` now return git's error, and every caller turns a failed listing into a one-line warning that names the tier, the worktree, git's cause and a way forward.
For the cause the goal asks to confirm, `TestFarmWorktreeFlowsOnOneLiveFarm` now starts its server with a runtime directory that holds a registered start, and commit d1e590f's `Root-Cause:` trailer names the freeze routing in farm processes, the defect the diff removes.
The PATTERN rule and background, gitexec's package doc and gaterun's package doc all describe the code that landed.

### [LOW] Warning for a failed pre-run listing never reaches the local run's log

**Location:** `internal/gatecli/tierrun.go#listUntrackedOrWarn`

**Issue:** When the listing taken before a local run fails, `listUntrackedOrWarn` prints the warning to stderr and logs it, then returns `listed=false`.
`runTierChecked` then returns at its `!listed` check without touching `result.log`.
When the listing taken after the run fails, the same warning is appended to `result.log` (`tierrun.go:205`).
A farm run writes it to the run's output in both cases.
So the tier's saved log of a local run looks like a checked run exactly when the listing failed before the run.
The goal's ask, a visible warning instead of an Info line, is met on stderr, so this is LOW.

## Rejected

- code-affected-set LOW, the literals `"tenter"`, `"lock"` and `.json` in `internal/testkit/tenterkit/tenterkit.go`: the diff moves the one existing test copy of these literals unchanged out of `freeze_linux_test.go` and adds none. The kit may not import `internal/gitexec` (PATTERN-test-isolation), whose constants are unexported, and the only exported tenter constant found, `tenting.Program`, names the program, not the registration layout. So no named constant exists that the kit could reference, and PATTERN-code-conventions is not broken by this diff.
