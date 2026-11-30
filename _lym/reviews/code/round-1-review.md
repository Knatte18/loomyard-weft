---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/gatecli/doc.go:584
    summary: "The package doc names the config key `memory_mb` bare on the added line 584 and the changed line 627, against PATTERN-config-key-names, which requires the full `<module>.<dotted path>` form."
    fix: "In internal/gatecli/doc.go, line 584, replace \"A shell with no `memory_mb` of its own\" with \"A shell whose tier sets no `gate.tiers.<tier>.memory_mb`\" (the build has no such key, so keep the sentence about a tier's or the build's shell true, for example \"A tier's shell with no `gate.tiers.<tier>.memory_mb`, and the build's shell,\"). On line 627, replace \"A tier's `memory_mb`\" with \"A tier's `gate.tiers.<tier>.memory_mb`\". The same doc already writes `gate.tiers.<tier>.timeout_min` in full at line 605."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/child.go:93
    summary: "A kernel OOM kill at the carried session cap is reported nowhere. runTiedChild forces capKilled false for a memoryLimit of 0, so the tier writes no stop line, and reed's pane OOM notice skips the kill because the kill now lands in a run-*.scope, not a lym-pane-* scope. Before the change, that notice told the parent orch. No test pins the carried-cap outcome either."
    fix: "In internal/gatecli/child.go, return the carried-cap kill separately: change runTiedChild to return (capKilled, carriedCapKilled bool, err error), with carriedCapKilled = treeKilled && memoryLimit == 0, and update its doc comment. In internal/gatecli/tierrun.go runInvocations, when carriedCapKilled is set, set stops.memoryCap to a new line from a new function beside tierMemoryCapLine. The line names the tier and says the kernel killed a process at the memory cap of the session the verb runs in, which the tier's scope carries, and it gives the way forward of setting gate.tiers.<tier>.memory_mb or raising that session's cap. Setting stops.memoryCap keeps the tier from being rerun. In internal/gatecli/build.go runBuild, log the carried-cap kill at Warn and write the same kind of line into the build's log buffer. Add a row to the internal/gatecli/tierrun_memorycap_linux_test.go coverage that runs an uncapped tier in a scope carrying a small cap and asserts the new line and the absence of tierMemoryCapLine. That needs the carried limit to be settable in a test; if no seam exists, name that gap to the parent rather than faking proc."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/tierrun_memorycap_linux_test.go:23
    summary: "The new scopeStartRefusal, reached from runInvocations (tierrun.go:676-678) and runBuild (build.go:54-56), has no test that reaches it and asserts its message."
    fix: "In internal/gatecli/tierrun_memorycap_linux_test.go, add a test, or rows of one table-driven test, beside TestRunTierMemoryCapThatCannotBeSetRefusesWithItsWayForward. It runs an uncapped tier through runTier and the build through execution.runBuild with env []string{\"PATH=\" + os.Getenv(\"PATH\"), \"DBUS_SESSION_BUS_ADDRESS=unix:path=\" + filepath.Join(t.TempDir(), \"no-bus\")}. namesUserBus then passes and systemd-run cannot reach a manager. Assert that the refusal holds \"did not start in a scope of its own\" and \"way forward:\". It skips where proc.MemoryCapCoversTree() is false, as the neighbouring test does. Unverified: that systemd-run with only that bus address and no XDG_RUNTIME_DIR fails without hanging; run it once to confirm."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/proc/memorycap_linux.go:152
    summary: "A shell with no cap of its own whose scope fails to start is refused even when ownMemoryMax returns 0, so no cap is carried. A run in place loses nothing there, and scopeStartRefusal's stated reason (it keeps the session's cap) does not hold. A tier or build that ran before, for example under a stale or hub-overridden DBUS_SESSION_BUS_ADDRESS or XDG_RUNTIME_DIR, becomes a refusal."
    fix: "In internal/proc/memorycap_linux.go runScopedPlatform, when limit is 0 and ownMemoryMax() also returns 0, run the scope attempt. If runMemoryCapped returns an error wrapping ErrMemoryCap with cmd.Process nil or cmd.ProcessState showing the scope never ran the command, reset cmd.Path, cmd.Args and cmd.ExtraFiles to their values from before the call and start it in place with startAndWait. Simpler alternative: skip the scope only when the carried limit is 0 and the probe's starter is missing, and keep the refusal only for a carried limit above 0. State the chosen rule in RunScopedVia's doc (internal/proc/memorycap.go) and in internal/gatecli/doc.go line 586."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/proc/memorycap_linux.go:131
    summary: "A carried cap always adds MemorySwapMax=0, so outside a reed pane, where the verb's cgroup may allow swap, the new scope is stricter than the cgroup it leaves and is killed earlier."
    fix: "In internal/proc/memorycap_linux.go, have runScopedPlatform read the verb's own cgroup's memory.swap.max next to memory.max, with a sibling of ownMemoryMax. Pass the result to scopeArgs, which sets MemorySwapMax to that value (or leaves it unset for max) on a carried limit, and keeps MemorySwapMax=0 for a limit the caller passed above 0. Update scopeArgs's and RunScopedVia's doc comments."
  - id: F6
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/proc/memorycap_linux.go:129
    summary: "scopeArgs puts CPUWeight=1 on every scope, including proc.RunMemoryCapped's, whose only production caller is internal/testcover/runner.go:231 for cmd/testtiming. The board entry asks for low weight on tier and build shells only."
    fix: "In internal/proc/memorycap_linux.go, give scopeArgs and runMemoryCapped a lowWeight bool parameter. scopeArgs adds -p CPUWeight=1 only when it is true. runScopedPlatform passes true. runMemoryCappedPlatform (so RunMemoryCapped), the probe in probeMemoryScope and RunMemoryCappedWithStarter in internal/proc/export_linux_test.go pass false. Drop the weight sentences from RunMemoryCapped's doc comment (internal/proc/memorycap.go:39) and from the RunMemoryCapped paragraph of internal/proc/doc.go (lines 45-47), and move them to the RunScopedVia paragraph. Keep the capped row of TestRunScopedVia_TheScopeHoldsALowCPUWeightAndItsMemoryLimit, which goes through RunScopedVia."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/tiers.go:59
    summary: "The MemoryMB field doc says 0 leaves the tier uncapped, and the refusal at tiers.go:271 calls a tier with no memory_mb an uncapped tier. Since the diff, such a tier's command carries the verb's own cgroup memory.max into its scope, so it has no cap of its own rather than none at all."
    fix: "In internal/gateslot/tiers.go line 59, change \"0 leaves it uncapped\" to \"0 sets no cap of the tier's own, so the command keeps the cap of the session that runs the gate\". At line 271, change \"or no memory_mb for an uncapped tier\" to \"or no memory_mb for a tier with no cap of its own\". Also change MemoryLimit's doc at line 63, \"0 for an uncapped tier\", to \"0 for a tier with no cap of its own\"."
---

### [BLOCKING] Config key `memory_mb` named bare in the package doc

**Location:** `internal/gatecli/doc.go:584`, and the changed line `internal/gatecli/doc.go:627`

**Issue:** `PATTERN-config-key-names` requires a config key named in a comment or doc to be written in full, `<module>.<dotted path>`.
The diff adds "A shell with no `memory_mb` of its own" and rewrites "A tier's `memory_mb` is the memory limit of its command's scope".
Both name the key `gate.tiers.<tier>.memory_mb` by its leaf alone, while the same doc writes `gate.tiers.<tier>.timeout_min`, `gate.memory_quit_mb` and `gate.busy_quit_sec` in full.
A listed-constraint violation is BLOCKING under this round's rules, however small.

### [MEDIUM] A kill at the carried session cap goes unreported

**Location:** `internal/gatecli/child.go:93`

**Issue:** For a tier without `memory_mb`, `runMemoryCapped` detects a kernel OOM kill at the scope's limit, the carried pane cap, and kills the rest of the scope (`internal/proc/memorycap_linux.go:254-261`).
`runTiedChild` then discards it with `capKilled = treeKilled && memoryLimit > 0`, so `runInvocations` sets no `stops.memoryCap` and logs `memory_cap_kill false` (`internal/gatecli/tierrun.go:660-664`).
The tier fails as an unexplained SIGKILL.
Before the change, the same kill landed in the pane scope, and `reedcli`'s OOM watch told the parent orch.
That watch reads only cgroups whose base starts `lym-pane-` (`internal/reedcli/oomnotice.go:89`), so it no longer sees the kill.
Net effect: an observability path is lost, and the change description's "A kill at the carried cap is not reported as a kill at the tier's `memory_mb`" leaves out that it is reported as nothing at all.
No test pins the carried-cap outcome (code-tests lens finding 2, merged here).

### [MEDIUM] The new scope-start refusal is never reached by a test

**Location:** `internal/gatecli/tierrun_memorycap_linux_test.go:23`

**Issue:** `scopeStartRefusal` is a new refusal on both the tier route (`tierrun.go:676-678`) and the build route (`build.go:54-56`).
No `_test.go` file reaches it or asserts its text.
The neighbouring capped-tier test shows the shape such a test takes.
An environment that names a user bus `systemd-run` cannot reach passes `namesUserBus` and fails the scope.

### [LOW] Refusal where no cap is carried

**Location:** `internal/proc/memorycap_linux.go:152`

**Issue:** When the verb's own cgroup sets no `memory.max`, `ownMemoryMax` returns 0 and nothing is carried.
A scope that fails to start still becomes `scopeStartRefusal`, whose doc gives as its reason that the scope "keeps the memory cap of the session".
Here there is no such cap, so a gate that ran before now refuses for no protective gain.
The bus check reads only `cmd.Env` entries (`gateEnv(os.Environ(), hubEnv)`), so a stale or overridden bus variable reaches this path.

### [LOW] Carried cap always forbids swap

**Location:** `internal/proc/memorycap_linux.go:131`

**Issue:** Once `ownMemoryMax` substitutes a limit above 0, `scopeArgs` adds `MemorySwapMax=0`.
A reed pane scope also sets swap 0 (`internal/proc/processscope_linux.go:87-88`), so panes match.
A verb in another capped cgroup that allows swap, such as an operator's terminal scope, hands its shell a scope stricter than the one it leaves.

### [LOW] Low CPU weight extended to `RunMemoryCapped`

**Location:** `internal/proc/memorycap_linux.go:129`

**Issue:** The board entry asks for a low `CPUWeight` on tier and build shells, and says nothing about `proc.RunMemoryCapped`.
`scopeArgs` adds the weight to every scope, so `internal/testcover`'s test binaries for `cmd/testtiming` get it too.
The commit message and the change description state the extension, but neither licenses it, and no `Pattern-Departure:` trailer does either.
The probe's scope carrying the weight is harmless, and it is covered by the same fix.

### [LOW] gateslot still calls a tier with no `memory_mb` uncapped

**Location:** `internal/gateslot/tiers.go:59`

**Issue:** The `MemoryMB` field doc ("0 leaves it uncapped"), the `MemoryLimit` doc ("0 for an uncapped tier") and the refusal text at `tiers.go:271` ("no memory_mb for an uncapped tier") describe the meaning the diff changes.
Such a tier now carries the session's cap into its own scope.

## Rejected

- code-tests finding 3, no Windows test of `runScopedPlatform` at limit 0: the branch is the pre-change in-place start (`start` then `wait`) moved behind a function, and every uncapped Windows tier run through `runTiedChild` reaches it. A dedicated test would pin a pass-through.
- code-affected-set finding F2, the `runInvocations` doc naming only the `memory_mb` refusal: its closing clause, "a refusal when a command could not be run at all", covers the scope-start refusal, so the doc is not wrong.
- Handler: the pane scope and the tier's scope now each hold a full copy of the pane cap, so the pane's total can reach twice it. The board entry asks for "the same `MemoryMax` as the pane scope it leaves", so this is the answer key's choice and not the diff's defect.
- Handler: only the verb's own cgroup's `memory.max` is carried, not a limit on a cgroup between it and the slice, nor `memory.high`. The change description states this as a design decision, and in a reed pane the verb's own cgroup is the capped pane scope, so the entry's case holds.
- Handler: merge danger `two-way` / `gate`. The diff changes no record or board format, no config meaning, deletes nothing and pushes nothing. What it can break is gate runs, plus the `cmd/testtiming` dev tool's weight, which F6 removes.
- Handler: leaving the pane cgroup does not break leftover killing (process-group kill and environment-marker kill both work across cgroups), the memory guard (it samples by process tree, and doc.go states the shared-level bound), or pause and teardown. No non-test code freezes or stops by cgroup.
