```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I list what reads, calls, asserts or documents it, and whether the diff left that correct.

**List: per change, the affected set and whether it is covered**

1. **`claudeengine.usageLimitFallback` moves to `shuttleengine.UsageLimitFallback`.** Users: `claudeengine/accountswitch.go` and its test. Searched for the old name across `.go` and `.md`: no reference is left. Covered.
2. **`sheddriver.extendDeadlineByPausedTime` is renamed `extendDeadline` and now takes `writeMarker`.** Callers: `concludeWait` and the new `settleExisting` call. Searched: no reference to the old name is left. The `sheddriver/doc.go` line is updated. Covered.
3. **`sheddriver.AgentShuttle` gains `UsageLimitWaitWithin`.** Implementers: `RunnerShuttle` (updated); `battencli/drive.go` `primeShuttle` and `tacklerDepsFor`, which pass through it; the `agentFake` and shedarbiter `fakeShuttle` test fakes (updated). The build gate decides whether everything compiles. Covered.
4. **`dobbyengine.AgentShuttle` gains `UsageLimitWaitWithin`.** Implementers: `beamcli.runnerAgentShuttle` (updated) and `tidyShuttleFake` (updated). Wired into `TidyShuttle` and `PrimeTidyShuttle` in `loop.go`, and into `BeamDescribe.Shuttle`, all through `runnerAgentShuttle` (`dobbydeps.go:580, 601, 783`). `dobbydeps_test.go` and `dobbydeps_integration_test.go` are left to the compile gate. `dobbyengine/doc.go` is updated. Covered.
5. **New `gatefixer.UsageLimitHolder` and its hold in `Await`.** Production Starters: `loomcli/wiring.go:888` (runner), `gatecli/cardfixer.go:187` (`rig.runner`), and the websterengine/webstercli/loomcli `gatefixer.go` Starters. Each is a `*shuttleengine.Runner` or passes one through, so the capability reaches production. `gatefixer/doc.go` is updated. Covered. The tests are not: they add stand-ins the rules forbid (F1).
6. **New `RunState.UsageLimitWaits` record key (`usageLimitWaits`).** Writers: `updateRelaunchRecord` and `updateUsageLimitWaits` → `updateRunState` (tolerant rewrite). Readers: `observePause`, `restoreUsageLimitWait`, `Runner.UsageLimitWaitWithin`, `gatefixer.usageLimitWaited`. Fits PATTERN-tolerant-records. The writer is covered; one test is not (F1).
7. **`AccountSwitcher` false answer now means the new wait; behaviour with no switcher is unchanged.** The interface doc in `hold.go` was not updated and is now wrong (F2).
8. **Load-turn hold now wakes every poll interval while it waits out a usage limit.** Rule document: the `loadturn.go` entry in `pattern/PATTERN-daemon-wakeups.md` describes only the back-off wake. Not covered (F3).
9. **Shuttle docs: `shuttleengine/doc.go`, the `wait.go` file doc, `apierrorretry.go`.** All updated. `docs/reference/claude-accounts.md:25-26` already says "A fixed worktree waits for the limit's reset." Covered.
10. **shedarbiter `concludeWait` re-attach and `settleExisting` extension.** `shedarbiter/doc.go` updated. Covered.
11. **Commit messages.** The range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and the task is a feature, so no Root-Cause trailer is owed. The removed accountrelaunch test row pinned the old false-switch behaviour, which the answer key replaces; it was not loosened. Covered.
12. **Declared PATTERN changes.** The directive declares none. Nothing to check.

**Findings**

- **F1 — BLOCKING, `design`, `internal/gatefixer/await_test.go:56-77` and `internal/gatefixer/fixture_test.go:42-51`.** The new gatefixer tests break PATTERN-test-stand-ins in two places:
  - `seedUsageLimitWait` hand-edits shuttleengine's `run.json` (unmarshal, set `usageLimitWaits`, rewrite). The rule says: "A record of another module is written by that module's own writer … The test edits no byte of either" (`pattern/PATTERN-test-stand-ins.md:21-22`).
  - `holdingStarter` is a new scripted stand-in for `shuttleengine.Runner.HoldAtUsageLimit`, the seam production fills with the runner. The rule: "when another module fills the seam in production, the fake simulates that module" (line 19), and "No change adds a stand-in this rule forbids" (line 85).
  - The inventory lists only `recordingStarter`, as a pass-through to the real runner (`docs/research/no-fake-other-modules/webster-shed.md:132`).
  - The fix: drive the real `Runner.HoldAtUsageLimit` over a limited events line, which records the wait through shuttleengine's own writer.
- **F2 — LOW, `consistency`, `internal/shuttleengine/hold.go:101`.** The `AccountSwitcher` doc still says "Without it, a usage limit is handled by waiting it out." After this diff, "waiting it out" is the specific uncounted wait, and an engine without the capability never gets it:
  - `switchAccountAtLimit` returns `limitUnhandled` when `!ok`, so the turn end goes to the API-error re-send (`accountrelaunch.go` diff, lines 72-75).
  - `HoldAtUsageLimit` returns false with no switcher (`usagelimitwait.go:658-660`).
  - The line predates the diff (base `hold.go:101`), but the diff's new behaviour is what makes it false.
- **F3 — LOW, `consistency`, `pattern/PATTERN-daemon-wakeups.md:47-49`.** The rule document says the load turn's hold "wakes once per back-off, from 30 seconds doubling to five minutes". During a usage-limit wait of up to seven days it now sleeps `min(sleep, interval)` and reads `reed.Status` every poll interval (`loadturn.go:220-227`), with no back-off. The diff leaves the listed description of that unbounded wait stale.

Tool calls:
1. Grep for the old names, `AgentShuttle` implementers and usage-limit docs: my context lacked the repository-wide reference set.
2. Read `docs/reference/claude-accounts.md` lines 15-75 and the `AgentShuttle` users in `battencli/drive.go` and `dobbyengine/loop.go`: needed to check the operator doc and the remaining seam users.
3. Grep docs and specs for deadline-extension wording, and `git grep` the base `hold.go`: needed to see whether other docs describe the extension, and whether the `hold.go` line predates the diff.
