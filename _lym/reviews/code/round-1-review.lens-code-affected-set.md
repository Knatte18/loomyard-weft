```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each thing the diff changes, I checked what reads or asserts it outside the changed lines.

**Per change, the affected set found and whether it is covered:**

1. **The `pauseHoldDuration` constant is removed** (`internal/githubclient/githubclient_test.go`, base line 629). The constant existed only so the tier0 sleep guard could resolve the old `time.Sleep(pauseHoldDuration)` calls.
   - No other reference to it exists in the tree.
   - `cmd/lym/tierpurity_test.go` has no `githubclient` allowlist entry.
   - The test no longer calls `time.Sleep`, so the guard has nothing to resolve.
   - Covered.
2. **A new package-level test type, `roundTripFunc`, is added** (`githubclient_test.go:629-632`).
   - No other declaration of that name exists in the `githubclient` test package (checked `transient_test.go`, `testmain_test.go`, `githubclient_windows_test.go`), so there is no collision.
   - Only `githubclient_test.go:724` uses it.
   - It sits in a `_test.go` file, which satisfies PATTERN-test-only-code.
   - Covered.
3. **The subtests of `TestAuthRT_HeldCallGetsItsFullDeadlineAfterRelease` are renamed, added or removed:** "a held call succeeds after release" and "cancelled after its own deadline passed during the hold waits for the moved deadline" are gone; two new subtests are added.
   - No doc, fixture, gate config or allowlist names any subtest.
   - `docs/research/speed/test-time-measure-2026-11-27/report.md:270` names the parent test with a 0.7 s figure. That file is a measurement report, which the prose rules exempt from going stale, and the test's name is unchanged.
   - Covered.
4. **The test's doc comment now states different rules.** The base comment's "A cancellation ends a held call unless the caller's own deadline had already passed" becomes "both during the hold and after the release".
   - This describes the test, not production code.
   - The production comment it mirrors, `requestContext` in `internal/githubclient/transport.go:68-69`, is unchanged and still describes the late-cancel rule. That is correct, because production code did not change.
   - The package doc's "The two deadlines" section (`internal/githubclient/doc.go:34-38`) quotes 5 s and 30 s production bounds that the diff does not touch.
   - Covered.
5. **Production behaviour (`authRT`, `requestContext`, `pauserecord.Network` / `Gate.Now`) is unchanged.** There are no callers, stencils or specs to update.
   - `Gate.Now` already exists as a seam (`internal/pauserecord/hold.go:257-258`) and is consumed at `hold.go:437-462`.
   - Covered.
6. **Repository rules that the changed test touches:**
   - PATTERN-test-speed's "Time is injectable" rule ("No test compares a measured real time to a bound a loaded machine can reach") is now met: no real sleep remains and the deadlines are asserted exactly.
   - The subtest "a held call's client timeout runs from the release" compares two wall-clock values with one hour of slack. That is not a time-versus-load bound.
   - "Tests run in parallel": the test stays non-parallel, and its doc comment names the process-wide gate as the reason (`githubclient_test.go:642`). The test also calls `t.Setenv`.
   - The test opens with `tiergate.Require(t, 0)` and nothing in it spawns a process, which fits tier0.
   - Covered.
7. **Declared PATTERN changes:** my directive declares none, so there is nothing to check.
8. **Commit messages and departures** (range `1e68c514c..HEAD`):
   - There are no `Pattern-Departure:` trailers.
   - The two `Loosened-Check:` trailers on `052d388ba` name:
     - the widening of the post-release window from 50 ms to one minute and one hour;
     - the removed assertion that a late cancel still ends in DeadlineExceeded after the moved deadline.
   - They do not name the replacement of the two unheld subtests' `DeadlineExceeded` assertions (diff lines 165-192). I judge those replacements no looser than the base: an exact sent-deadline equality is a stricter pin of "keeps its deadline" than the base's run-past-the-deadline check, so no trailer is needed. The code-tests lens and the handler own that verdict.
   - The trailers quote measured figures ("ended after 0.25 s with hits = 0"). The repository doc they point to, `docs/research/weaver-tuning-bench.md:34`, records only that the test failed once, not those figures. I could not check the figures against any file in the tree. Whether they count as measured is the handler's call under "Loosened checks".

**Findings:** none. Every member of the affected set is left correct by the diff.

Tool calls:
1. A grep of the tree for `pauseHoldDuration`, the test name and the removed subtest names. My context did not show references outside the test file.
2. A grep of `cmd/lym/tierpurity_test.go` for a `githubclient` allowlist entry, and of `doc.go` for deadline wording. My context lacked the guard allowlist and the package doc.
3. A read of `internal/githubclient/doc.go:30-54`, to check that the package doc's deadline section is untouched by the test's claims. My context lacked it.
4. A grep of `docs/research/weaver-tuning-bench.md` for the flake evidence the trailers cite. My context lacked the doc's contents.
