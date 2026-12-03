```yaml
lens: code-tests
outcome: reported
```

My lens: the tests of the diff (code-tests).

Each critical behaviour and the test that pins it:
- **`farmBar` returns the plain-worktree reason when `e.plain` is set.** Pinned by the new `TestFarmBar` row "a call in a plain worktree stays local" (`internal/gatecli/farmroute_test.go:48`).
- **`runTest` sets `plain` from `plainRoot`, so a real call in a plain worktree reaches the bar.** No test pins this. `TestFarmBar` builds `execution` by hand with `plain: tt.plain` (`farmroute_test.go:101`). The one plain-worktree integration test runs without the farm (`test_integration_test.go:2547-2582`). The only tests that set a farm leaser (`farmchoice_test.go:176`, `farmroute_integration_linux_test.go:159,204`) run no plain worktree. If someone dropped `plain: plainRoot != ""` (`run.go:171`), every test would still pass.

Narrow tests: none. The diff adds a row to the existing table test, not a new test.

Findings:

1. MEDIUM, class `design`, location `internal/gatecli/run.go:171`. Summary: no test would fail if the `plain: plainRoot != ""` wiring broke, so a plain worktree's tier run could again lease the farm and ship its tree unnoticed. That is the defect this task fixes. Evidence:
   - `run.go:171` sets the field.
   - `farmroute_test.go:101` sets `plain` by hand.
   - `test_integration_test.go:2547-2582` runs the plain-worktree call with no farm.
   - A grep found no gatecli test that pairs a plain worktree with a farm leaser.

   Fix: extend the existing plain-worktree flow in `test_integration_test.go` (around line 2560), or an existing farm-leaser flow test, so a call in the plain worktree runs with a farm on and a stand-in leaser. Assert that the leaser gets no `Request` and that the run's record shows it ran locally. Do not add a new test.

Tool calls:
- One grep of the gatecli `_test.go` files for plain-worktree setup and `farmLeaser` stand-ins. My context held no test file except the diff and one span of `test_integration_test.go`, so I needed it to know whether any test drives the wiring. I created no throwaway repositories.
