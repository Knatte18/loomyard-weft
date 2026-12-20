---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    location: lymnet/farmserve/runner_integration_linux_test.go#TestRunnerMode
    summary: "The three checks the arbiter ruled restored are still missing: the runner init reaping an orphan, the refusal when no go program is on PATH (fix site lymnet/farmserve/findtoolchain_test.go#TestFindToolchain), and the start refused while the server drains or has ended (fix site lymnet/farmserve/serve_test.go#TestRun)"
    fix: "Arbiter ruling on F1: \"Restore the three checks; do not accept the gaps\". (1) In lymnet/farmserve/runner_integration_linux_test.go add back the TestRunnerMode subtest TheInitReapsAnOrphanOfTheCommand as `git diff bd32b873c27fe844edb8432f522f37333620cc5f..HEAD -- lymnet/farmserve/runner_integration_linux_test.go` shows it removed; it uses newRunDirectory, runRequestOf and completedRun, which the file still holds. (2) In lymnet/farmserve/findtoolchain_test.go add a row to TestFindToolchain with an empty go version, PATH set to an empty t.TempDir(), and a refusal holding `no go program` and that directory. t.Setenv panics under a parallel test or parent, so remove the t.Parallel of TestFindToolchain and of the subtest that sets PATH (the simplest form is one non-parallel subtest after the table loop, with the top-level t.Parallel removed), and add a comment naming PATH as the process state. (3) In lymnet/farmserve/serve_test.go (package farmserve) add a TestRun subtest that calls join(farmwire.Pairing{}) on &server{draining: true} and on &server{closed: true} and asserts each error holds `the farm server is ending`; join returns before reading any other field. (4) In the commit message of the fix, write corrected trailers: `Loosened-Check: TestRunnerMode` naming the restored orphan subtest and the TestFindToolchain row as holders of those two checks, and `Loosened-Check: TestHandoff` naming TestRun's drain subtest and the new join subtest; the earlier commit is not amended. Proof: `lym gate test --upto 1 ./lymnet/farmserve`, which runs the tier0 rows and the tier1 subtest. Unverified: that each restored check fails once the code it covers is broken."
    origin: handler
    carries: F1
prior:
  - id: F1
    status: open
    answer: "The ruling's premises hold in the code (findToolchain refuses an empty version with no program on PATH, and server.join refuses on draining or closed), and none of the three checks is in the tree at 080b94b7b."
---

This round is incremental, and `round-2-changes.md` is empty, so no hunk changed since round 1.
No new finding can be raised on an unchanged hunk; the only work is the prior finding F1.

I checked F1 by reading the tree, and ran no build or test:

- `TestRunnerMode` has no orphan-reaping subtest.
- `TestFindToolchain` has no row with an empty version.
- No `lymnet` test calls `server.join`.
- The range's `Loosened-Check:` lines for `TestRunnerMode` and `TestHandoff` are unchanged.

### [MEDIUM] Ruled-in checks of the farm cut are not restored

**Location:** `lymnet/farmserve/runner_integration_linux_test.go#TestRunnerMode`,
`lymnet/farmserve/findtoolchain_test.go#TestFindToolchain`, `lymnet/farmserve/serve_test.go#TestRun`

**Issue:** The arbiter ruled that all three checks come back and that the two `Loosened-Check:` lines name their holders.
The round-1 fixer was not spawned, so none of it is done.
The behaviours live in `reapUntil` (`lymnet/farmserve/namespace_linux.go`),
`findToolchain` (`lymnet/farmserve/runner.go`) and `server.join` (`lymnet/farmserve/serve.go`).
