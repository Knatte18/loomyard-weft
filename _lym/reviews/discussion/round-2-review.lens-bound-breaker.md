```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked the record's bounds, guarantees and claims about existing code, built counterexamples where I could, and listed each claim as held or broken.

**Claims attacked**

- D1, "`bashlookup` holds two tests of two behaviours, both already tables": held. The snapshot counts 3 top-level tests with `TestMain` included.
- D2, "`dispositionCandidate` and `leftoverThenAgeVerdict` take every fact but the output-file check as a value already": held (attach.go:509, :594).
- D2, "`attach_asking_test.go` table-tests the former": partly broken. Its table covers only the relaunching-record branch (attach_asking_test.go:24 `TestDispositionCandidate_RelaunchingRecord`).
- D2, "`startupTickCap` and `Run.startRetryable` are pure already": held (startupsetup.go:66 reads only run fields).
- D2, "`classifyStartupWindow` and `classifyDeadlineExpiry` are separate audited methods already": held (wait.go:1738, :1750; enforcement test's audited sets).
- D2, `expiredTurnEnd` move with its `allOutputFilesExist` call kept in it: held. The audited count stays `expiredTurnEnd: 1`, and the moved choice returns no negative marker.
- D2, gate transitions move out of `handleGatedBoundary`, `evaluateGate` and `gateRecheckDue`: held against D3. `handleGatedBoundary [Errorf]` stays 1, and `evaluateGate` builds its errors with `errors.New` (wait.go:593), which the scan does not count.
- D2, usage-limit mapping moves out of `switchAtLoadLimit` and `switchAccountAtLimit`: held against D3. Neither function holds a counted return (accountrelaunch.go:57-186).
- D3, "a moved rule leaves every count unchanged" and the bound "fails on an added exit or a dropped guard in its six scanned files; reads none of the new files": held as stated. The scan list is at completionsignal_enforcement_test.go:36.
- D3, `PATTERN-shuttle-provider-seam` names the four functions: held (pattern/PATTERN-shuttle-provider-seam.md:110-114).
- D4, "a plain `fakeEngine` holds no opt-in capability but `ForkAuditor`": **broken**.
- D4, "one wrapper type per capability set …, embedding `fakeEngine`", as the way to reach absent-capability branches: **broken**.
- D5, "the plugin-hook rows drive `RunPluginHook`, which starts its command with `os/exec`, so they go uncounted before and after": held (pluginhook.go:196, testcost.go:25-27).
- D5, the creel mail hook's four arms are rows no `tier0` row can reach: held (hookcmd_integration_test.go:614-660).
- D5, the env-file kind runs under `bash`: held (envfile_integration_test.go:110).
- D5, the sandbox probe's missing-executable and signalled exec cases are kept: held (sandbox_test.go:45, :66).
- D6, the kept tests exist: held. These are `tentcredentials_test.go` at `tier1` with the tenting probe (:27, :35), `TestClaude_HolderInAnotherPIDNamespace` (resume_linux_test.go:20), and the six named tests (tenter_test.go, tenterreach_test.go, brokered_test.go).
- D6, the six names are cited by a pattern background or another run's record: held. Five are cited in `PATTERN-tent-git-writes.md` and `PATTERN-strand-broker.md`. `TestCodeRunConfinement` is cited by no background; it rests on the Open risks claim about `tent-policy-agent-cache`'s record.
- D7, "the `latest` entry is the newest cost a gate run of this task measured of that package in that tier": held for one passing local call. **Broken** for a farm-placed call and for a failed package.
- D7, a whole-package `tier1` call with `--no-carry` records package costs: held. The ratchet is on with no filter or copies (ratchet.go:81-82), and `checkCosts` writes `PackageCosts` (ratchet.go:219-234).
- Constraints, "package_costs held no `tier1` row": held. The observed report holds only `tier: 2` rows.

**Findings**

1. **BLOCKING, design.** `_lym/discussion/decision-record.md:111-113` (D4, root-package bullet).
   - **Summary:** D4 says a plain `fakeEngine` holds only `ForkAuditor`, but it also implements `SetupScreenGuide` and `InterruptGuard`. Every wrapper "embedding `fakeEngine`" therefore carries all three, so no wrapper D4 allows can make those capabilities absent.
   - **Evidence:**
     - `fakeEngine` defines `SetupWayForward` (fakes_test.go:450), which is the whole of `SetupScreenGuide` (engine.go:176-179).
     - It defines `RunningTurn` and `InterruptSettle` (fakes_test.go:460, :462), which make up `InterruptGuard` (engine.go:602-608).
   - **Counterexample:** These absent-capability branches are reached today only through types that embed the `Engine` interface, not `fakeEngine`. Examples are `type auditHidden struct{ Engine }` (wait_test.go:1326) and `backgroundWakeEngine struct{ Engine }` (hold_test.go:61). A plan that follows D4 cannot reach them:
     - `finalize`'s refusal of a fork-authorized done run whose engine has no fork audit (wait.go:2067, an audited `finalize [Errorf]` site);
     - `guardedInterrupt`'s no-running-turn-reading refusal (interruptguard.go:34-36);
     - `notStartedError` without a guide (startupsetup.go:57).
     The plan loses their tests, or breaks D4's text.
   - **Fix:** Correct the sentence: the plain fake holds `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`. Let the rig files also declare hider types that embed the `Engine` interface over a `fakeEngine`, one per capability set an absent branch needs.

2. **MEDIUM, design.** `_lym/discussion/decision-record.md:191-196` (D7).
   - **Summary:** D7 names no host for the before and after calls. A `tier1` call may run on the farm (`farm: true` in gate.yaml, `--host` defaults to `beam.gate_host`). There a host-skipped test is moved to a separate local run whose cost never enters the record's `PackageCosts`, so `latest` holds a partial package cost.
   - **Counterexample:** On the farm, `TestClaude_HolderInAnotherPIDNamespace` skips when the host refuses an unprivileged PID namespace (resume_linux_test.go:32). `runSkippedHere` reruns it locally and records only `SkippedRerun` counts (farmroute.go:812-841). The before call might run locally and the after call on the farm, which compares different test sets. `PATTERN-test-speed.md:381` says a run that skipped tests for what the host lacks is no whole-package measurement.
   - **Fix:** Require `--host local`, or the same host, for both measuring calls, and require that neither call's record shows host skips.

3. **LOW, design.** `_lym/discussion/decision-record.md:194-196` (D7).
   - **Summary:** A failed package writes no cost, because `checkCosts` keeps only packages that were measured, did not fail and printed a cost line (ratchet.go:223-226). If the after call fails a package, the read "right after" returns `latest` from an earlier card run of the slug.
   - **Fix:** State that a measuring call counts only when it passed, and that its `calls` row shows `failed: 0`.

4. **LOW, consistency.** `_lym/discussion/decision-record.md:72-74` (D2, attach disposition).
   - **Summary:** "`attach_asking_test.go` table-tests the former" overstates the coverage. The table covers only the relaunching-record branch (attach_asking_test.go:24). The tracked-live-terminal, dead-pane, binding-cleared and untracked branches are reached only through attach flows, so fold-only gives their narrow tests no existing table to fold into.
   - **Fix:** Name that table as the one the other branches' cases join as rows.

**Tool calls**

- Grepped the six D6 test names in `pattern/` and the records, and checked the `tentcredentials`, `resume_linux` and `transcriptread` kept-test claims: the manifest did not cover D6's kept list.
- Grepped `SkippedRerun` and the filter and cost flags in `internal/gatecli`: I needed to know how farm runs and the ratchet affect the recorded cost, one hop past `report.go`.
- Read `farmroute.go:790-845` `runSkippedHere`: this is how a farm run's host-skipped tests are rerun and recorded, which the manifest lacked.

I created no throwaway repository.
