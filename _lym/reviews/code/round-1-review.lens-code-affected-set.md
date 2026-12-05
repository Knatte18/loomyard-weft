```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. I traced every member of the set this diff affects and found nothing left wrong.

**Each change and what it affects**

1. **The stubs and their directories are now made in the parent test, before it calls `t.Parallel()`; each subtest captures its own `dir` and `stub`.** This is a change inside the test only. No production symbol, signature, output, key, message or file shape changes: `git diff --stat` over the range shows only `internal/termwindow/termwindow_integration_test.go`.
   - **Callees.** The test still passes the same `stub` and `dir` values to `attachLineWaiting` (`internal/termwindow/termwindow.go:198`). That function is unchanged. Covered.
   - **The same-file sibling `TestLauncher_OpenRunsTheChosenCommandLine`** (`termwindow_integration_test.go:22`) writes no executable in its parallel part. It only writes a marker file through `sh -c`. Not affected.
   - **`termwindow_test.go` and `testmain_test.go`** do not reference this test's stubs. Not affected.
   - **Rule `PATTERN-test-speed`, "Tests run in parallel"** (`pattern/PATTERN-test-speed.md:244`): a test calls `t.Parallel` unless it touches process-global state. The test still calls `t.Parallel`, now at line 160, and each subtest calls it at line 165. Satisfied.
   - **Rule `PATTERN-test-speed`, one `tiergate.Require` tier:** `tiergate.Require(t, 1)` still runs first. Its skip path (`internal/testkit/tiergate/tiergate.go:70-71`) skips the test before any stub is written. Covered.
   - **Rule `PATTERN-test-isolation`:** temp dirs still come from `t.TempDir()` under `tmuxkit.Main`. The parent's TempDir cleanup runs after its parallel subtests finish. Covered.
   - **Rule `PATTERN-test-stand-ins`:** the stub stands in for the lym binary exactly as before. The diff changes no stand-in. Not affected.
2. **Rule documents (`PATTERN.md`, `pattern/`, stencils, docs).** None describe this test. The directive declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing.
3. **Commit messages and departures.** Commit `543cd295f` carries a `Root-Cause:` trailer. It has no `Pattern-Departure:` trailer and needs none, because the diff departs from no entry. It has no `Loosened-Check:` trailer and needs none, because no assertion, tolerance or limit was widened or removed. Both assertions (`status 3`, `kept-shell`) and the 30-second timeout are unchanged.

**Findings:** none.

One item is outside my lens, for the handler. The change description says "Sibling tests elsewhere in the repository already write their stubs this way." But the sibling I saw handles the same race differently: `internal/beamcli/dobbyreexec_integration_test.go:44-61` retries on ETXTBSY. So this claim may need checking under the rubric's "The change description" bullet.

I created no throwaway repositories.

**Tool calls**
1. `git diff --stat` over the range, plus a grep of `pattern/PATTERN-test-speed.md`, `PATTERN-test-isolation.md` and `PATTERN-test-stand-ins.md` for parallel and stub rules. My context lacked the range's full file list and the text of those background files.
2. `pattern/PATTERN-test-speed.md:236-260` and `tiergate.Require`. My context lacked the parallel rule's wording and how `Require` skips before the stub writes.
