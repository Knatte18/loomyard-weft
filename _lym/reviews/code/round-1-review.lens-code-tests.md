```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff (lens code-tests).

**Per behaviour, the test that pins it:**

- **`t.Parallel` on the 12 tmux-tier tests and the tier0 guard.** This changes how the tests run, not production behaviour, so no test row needs to pin it. Each test keeps its own assertions unchanged (diff `001-internal-loomcli.diff` lines 9–162). A fixture that shares state between parallel tests would show up as failures in the tier run itself, and the after-run log `20261130T202048Z-tier2-911637` shows 2305 passed and 0 failed.
- **`startOK` now takes `extraEnv` and appends it to a copy of `skipWalkPush`** (`smoke_starttail_test.go:76-86`). It is pinned by `TestSmokeStart_NeverAttachesAndAddsNoOperatorStrand` itself.
  - The first call passes no extra variables and gets the same environment as before.
  - The second call passes `TMUX=<reed server identity>`.
  - `append(append([]string{}, skipWalkPush...), extraEnv...)` copies before appending, so the package variable `skipWalkPush` is never aliased or mutated. That matters now that other parallel tests read it.
  - `lymbin.RunWithEnv` appends the extra variables to `os.Environ()` (`lymbin.go:175-176`), and `os/exec` keeps the last value of a repeated key, so the passed `TMUX` wins over an inherited one.
  - The attach regression the test's name rules out is still detected: the `reedAttachedClients` before/after comparison at `smoke_starttail_test.go:103-109`, plus the ok-envelope check at line 83, which fails on a TTY-less attach.
  - No in-process step in this test read `TMUX` after the old `t.Setenv`. The old restore ran before `registerBootstrapTeardown`'s cleanup, so the teardown never saw it, and coverage is equivalent.
- **No production code changed** (diff stat: only `_test.go` files), so no production behaviour is added or changed that would need a new row.

**Findings:** none.

**Test economy:** the diff adds no test, assertion or row, so there is no duplication, tautology or prose assertion to flag.

**Tool calls:** none. My inherited context already held the diff, `smoke_starttail_test.go`, `smoke_helpers_test.go`, the lymbin env handling and the gate run logs.
