```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would catch its break, and flag narrow tests the diff adds that one broad test could hold.

**Critical behaviours and the tests that pin them:**

- **`stepAutonomy` with a given directory and child environment.** It writes the beam's next level, leaves the prime's alone, and refuses under a winning local override, naming the way forward. Pinned by `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` (`internal/beamcli/autonomytoggle_integration_test.go:67-68`). It passes the beam's anchor as `dir` and the skip-carrying `env`, steps twice and checks the override error (lines 46, 64).
- **The verb's call path: `lymcwd.Getwd`, then `stepAutonomy(dir, selfexec.LymBinary, nil)`** (`autonomytoggle.go:107-110`). No test covers it, but it is not critical. A break here would show as an error on the toggle bar and would not land wrong code, lose data or corrupt a record. It is a single call-path case, so no finding.
- **Stale-stamp reconcile of the hub base before wiring.** Still pinned by `TestWireDobby_StaleStampReconcilesTheHubBase` (`dobbydeps_integration_test.go:858-880`). It still calls `wireDobby` on the prime and asserts the old key is nested in the hub base `loom.yaml`. Nothing it read lived in the beam pair, board entry or pawl run that the landing rig seeded.
- **Old loom keys under a stale stamp are moved before the strict caps load.** Still pinned by the stale half of `TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig` (`dobbydeps_integration_test.go:844-853`). It asserts soft 7 and hard 9 through `hubLandDeps(stale.Location).CodeReviewCaps()` over a hub copy whose committed base holds the old keys.
- **Creel posts carry no inherited strand signature.** `TestMain` now unsets `agentname.StrandNameEnv` once (`testmain_test.go:17-19`), and three tests depend on that:
  - `TestHubIntakeDeps_ReadsTheBoard` (`dobbyintake_integration_test.go:145`)
  - `TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy` (`dobbynoticestamp_integration_test.go:169`)
  - `TestHubDobbyDeps_RunListingPostsARefusedAutonomy` (`dobbynoticestamp_integration_test.go:181`)

  All three keep their assertions. This is test infrastructure, not a product behaviour.
- **Re-exec onto a replaced binary.** Still pinned by `TestDobby_ReexecsOntoAReplacedBinary` (`dobbyreexec_unix_integration_test.go:121-131`). The poll is bounded by `reexecDeadline` through `waitUntil` (`dobbyreexec_integration_test.go:21-30`), and the assertions are unchanged.

**Narrow tests added:** none. The diff adds no test function; it only changes existing ones.

**Findings:** none.

**Tool calls:** none.

**Throwaway repositories created:** none.
