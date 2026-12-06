```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the Goal's work points and looked for work points the diff leaves unbuilt.

**Decisions** (from the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** find where the farm integration tests spend their time, per test, rig setup against the run itself.
- **G2a:** share one live farm and one built lym across the tests where the rig allows.
- **G2b:** move any decision still asserted through a live farm into `farmcore` tier0 rows.
- **G2c:** keep only a few broad tests for what a live farm alone shows.
- **G3:** measure on the final commit, two runs per tier against the base, and give both in the change description.

**Changes and what they trace to:**
- **C1:** `farmcore.AttemptEndOf` and `AttemptFacts` (`internal/farmcore/attempt.go`), `TestAttemptEndOf` (`attempt_test.go`), and the switch in `runFarmAttempt` now calling it (`internal/gatecli/farmattempt.go:625-646`). Traces to G2b.
- **C2:** drops the live rows that only provoked one attempt end: the pytest no-JUnit row and the farm refusal row in `farmattempt_integration_linux_test.go`, the low-free-space fallback row in `farmroute_integration_linux_test.go:202-206`, and the `shrinkRAMRoot`/`shrinkRAMRootSource` helpers with their imports. Traces to G2b and G2c.
- **C3:** `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` drops its local comparison run and its second restore, and moves the package aside and back instead (`farmdotnet_integration_linux_test.go:246-316`). Traces to G2c. The `gate` closure returning a zero record when the hub holds none (`:209-216`) is forced by C3.
- **C4:** `farmRig.serverUmask` and the `/bin/sh` umask wrapper (`farmrun_integration_linux_test.go:129-131, 265-268`); the umask test now runs in parallel (`farmdotnetumask_integration_linux_test.go`). Traces to G2a/G2c as a cut in wall time.
- **C5:** `internal/farmcore/doc.go`, `docs/overview.md:325` and `pattern/PATTERN-leaf-packages.md:191-192`. Forced by C1 (the package's described contents changed).
- **C6:** the study's index entry (`docs/research/README.md:453`) and preamble (`report.md:21-29`). Forced by `PATTERN-research-preamble`, since the change acts on that study. It also carries G3's figures.

**Each decision and the changes that build it:**
- **G1:** none in the diff. The change description gives a qualitative account only (the 6-unit budget, 2 units per farm test, .NET tests and shared flows taking most of the time), with no figures per test for rig setup against the run.
- **G2a:** none. No new sharing of a farm or of lym. The summary justifies most cases: lym is already built once per binary (`internal/testkit/lymbin/lymbin.go:41`, `sync.Once`), the listener tests keep their own hubs, and the Python test needs its local run. The two .NET tests still each build their own `newDotnetFarmRig`, restore, start a farm and wait for provisioning (`farmdotnet_integration_linux_test.go:249-254`, `farmdotnetumask_integration_linux_test.go:22-26`). That is gapped; see F1.
- **G2b:** C1 and C2.
- **G2c:** C2, C3 and C4.
- **G3:** C6 and the summary's `## Times` table. The figures come from `fe0fd7b34`, not the final commit `cfde4bea0`, but the summary states the later commit changes docs alone, so I raise nothing.

**Findings**

**F1**
- **Severity:** MEDIUM
- **Class:** scope
- **Location:** `internal/gatecli/farmdotnetumask_integration_linux_test.go:19-34`
- **Summary:** G2a asks to share one live farm where the rig allows, but the umask 077 .NET test still builds a second .NET farm rig, restore, farm start and provisioning. The summary's only reason for keeping it apart is refuted by its own account. It says the umask check "went back to its own test" because the shared farm's second run crashed the CLR. It then says "the crash then showed again in a tier2 call with no umask on that farm, so the umask is not its cause." With that cause ruled out, the check can run on the package test's farm, started under umask 077 through `serverUmask`. That adds no farm run, since that test already makes two, and saves a whole .NET rig. Either fold it back, or give a reason the rig does not allow it.
- **Evidence:** `_lym/landing/summary.md`, `## Design decisions`, first bullet; `farmdotnet_integration_linux_test.go:249-254`; `farmdotnetumask_integration_linux_test.go:22-26`; commit `4db219059`'s message.

**F2**
- **Severity:** LOW
- **Class:** scope
- **Location:** `_lym/landing/summary.md` (opening paragraph)
- **Summary:** G1 asks to find where the farm integration tests spend their time, per test, rig setup against the run itself. The change description gives no figures per test for either. The choice of what to cut, the .NET rigs and the shared flows, rests on an unmeasured claim that they "were most of that work". The fix is to add the per-test setup and run times the cut was chosen from.
- **Evidence:** `_lym/landing/summary.md`, first paragraph; board entry Goal, `## Work`, first bullet.

**Tool calls**
1. grep across `internal/gatecli/farm*_integration_linux_test.go` for `newFarmRig`, `newDotnetFarmRig`, `startFarm` and `func Test`, and across `internal/testkit/lymbin` for build-once code. My context lacked which tests build their own rig and farm, and whether lym is built once (G2a).

I created no throwaway repositories.
