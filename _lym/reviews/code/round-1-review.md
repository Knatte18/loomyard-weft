---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/testkit/lymbin/farm_integration_linux_test.go#TestStartRootFarm_SkipsUnderNoNewPrivs
    summary: The test asserts only that the subtest skipped, so on a host without newuidmap, newgidmap or a subordinate range it passes even with the no_new_privs check removed.
    fix: "In farm_integration_linux_test.go (package lymbin_test), add a test-local type that embeds testing.TB and overrides Skipf to record fmt.Sprintf(format, args...) in a field and then call the embedded TB's Skipf, so the subtest still ends as a real skip. In the subtest, pass a value of that type wrapping the subtest's t to lymbin.StartRootFarm in place of t. After t.Run returns, keep the started.Skipped() check, and add a check that the recorded message equals the literal \"lymbin: a root-mode farm needs the setuid newuidmap and newgidmap, which run without privilege under no_new_privs\". Unverified: that the test then fails with the check removed, since no host without the map programs was run."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmdotnetrootmode_integration_linux_test.go:66
    summary: The doc comment of the test this task exists for lists when it skips, and it does not name the no_new_privs skip, which now applies in every farm run.
    fix: "In internal/gatecli/farmdotnetrootmode_integration_linux_test.go, change the doc-comment line of TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests that reads \"It skips on a host that grants the user no subordinate range, and under a hard core file size limit below 1.\" to \"It skips on a host that grants the user no subordinate range, under no_new_privs, as inside a farm run, and under a hard core file size limit below 1.\""
---

The diff does what the board entry asks.
`StartRootFarm` reads the calling thread's no_new_privs flag before anything else, skips with a reason that names it, and otherwise runs as before.
The farm's seccomp filter lets `prctl` through, so the read works inside a farm run.
The two findings are minor.

### [LOW] The new test cannot tell the no_new_privs skip from the other skips

**Location:** `internal/testkit/lymbin/farm_integration_linux_test.go#TestStartRootFarm_SkipsUnderNoNewPrivs`
**Issue:** `subordinateRanges` skips before any map write on a host that lacks the map programs or a subordinate range.
On such a host the test still passes with the fix reverted, because it checks only `Skipped()`.
A farm run without `newuidmap` on PATH, as in `20261204T114948Z-tier2-1672587.log`, is such a host.
The change description names this limit, but the test can close it by checking the skip message.

### [LOW] The caller test's doc comment omits the new skip

**Location:** `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:66`
**Issue:** The comment lists when the test skips: no subordinate range and a hard core limit below 1.
Through `StartRootFarm`, it now also skips under no_new_privs, which means in every farm run, and that skip is the point of this task.

## Rejected

- Reading the flag with `prctl` in place of `/proc/self/status`, as the entry's brackets name it: the farm syncs no_new_privs to every thread through `SECCOMP_FILTER_FLAG_TSYNC` (`internal/farmserve/sandbox_filter_linux.go`), so both reads agree in the case the entry is about. The thread read is also the one the map programs' fork inherits, and the change description gives this reason.
- The no_new_privs skip runs before the PATH and subordinate-range skips: each one is a skip, and under no_new_privs the map write would fail whatever the host grants, so naming no_new_privs is accurate.
- `tb.Fatalf` on a failed prctl read: the farm filter allows `prctl`, and `PR_GET_NO_NEW_PRIVS` fails only on a kernel older than 3.5, so this path guards an impossible state and does not apply to the case the entry names.
- A locked thread or no_new_privs leaking from the new test: the goroutine ends with its thread still locked, so the runtime ends the thread too. The runtime also starts new threads from its template thread while a thread is locked, so the flag cannot reach another test.
- Tier choice: tier1 is the lowest tier that allows a `lymbin.` reference, and the test passes there whether or not the host has the map programs, since the no_new_privs skip comes first.
- `Root-Cause:` trailer: it names the missing no_new_privs check, which is the defect the diff removes.
- Merge danger `two-way` / `testkit`: the diff changes only a test kit and one test, and no record format, config or outward push.
