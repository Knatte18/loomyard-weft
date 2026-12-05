```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points under the code-scope lens.

**Decisions** (the record has no `Added after Discussion` entries, so the board entry's `## Goal` is the whole list):
- **G1:** `lymbin.StartRootFarm` also skips its test, naming the reason, when its own process runs under `no_new_privs` (`NoNewPrivs: 1` in `/proc/self/status`). The test then still runs where setuid helpers work and skips inside a farm run.
  - Built by C1.
- **No other goal point.** The `## Seen`, `## Other runs` and `## Cause` sections are evidence, not work.

**Changes:**
- **C1:** the `no_new_privs` read and skip at the top of `StartRootFarm`, plus the two doc-comment lines that describe it (`internal/testkit/lymbin/farm_linux.go:123-130` and `:118-119`).
  - Traces to G1.
  - The read uses `prctl(PR_GET_NO_NEW_PRIVS)` on the calling thread, not `/proc/self/status`. The entry names `/proc/self/status` only in brackets to show which flag it means, not as a required way to read it.
  - Inside a farm run every thread has the flag (`internal/farmserve/sandbox_filter_linux.go:40-50` syncs it to all threads through `SECCOMP_FILTER_FLAG_TSYNC`), so both reads give the same answer in the case the entry is about. This is no scope departure.
  - The skip message names the cause: "run without privilege under no_new_privs" (`farm_linux.go:128-129`).
- **C2:** the new test `TestStartRootFarm_SkipsUnderNoNewPrivs` in `internal/testkit/lymbin/farm_integration_linux_test.go`.
  - Forced by C1: it is the regression test for the behaviour C1 adds, and the `Root-Cause:` trailer names that behaviour as the fix.

**Findings:** none. Every change traces to G1 or is forced by C1, and G1 is built. I found no unrequested scope and no unbuilt decision.

Tool calls: none. My context already held the diff, the decision record, the commit message and the farm's filter.

Throwaway repositories created: none.
