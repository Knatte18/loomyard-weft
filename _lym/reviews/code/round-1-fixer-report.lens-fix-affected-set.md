```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the set searches for F1, F2, F4 and F10. I found no new gaps beyond what the fixer is already deferring.

Findings: no new findings. Two known leftovers remain, both of which the fixer plans to defer:

- **F1 (LOW, already known):** the fakes the review named are still in `internal/dobbyengine/runstall_test.go:43-52` (`DeclaredWait`, `VerifyMarker`, `TimingMedians`, `RowPhase`). The grep finds no other stand-in for these four seams in any test file. The `severe_test.go` `DeclaredWait` fake is gone.
- **F2 (LOW, already known):** `internal/battencli/dobbynotice_test.go:185` still writes the verify marker by hand through `writeRecord`. The other `writeRecord` hits are unrelated helpers in other packages, plus the empty approval file at `dobbynotice_test.go:135`, which is only checked for presence.

Sets checked and covered:

- **F10:** every user of `TimingMedians`, `timingMedians`, `overrunBound` and `readRunningStalls` takes `ctx` now. That covers the seam type at `severe.go:140`, the call at `severe.go:333`, `runstall.go:183`, `runstall.go:256`, `runstall.go:264`, `runstall.go:275`, `runstall.go:291`, `beamcli/dobbydeps.go:1166-1176`, and the test fake at `runstall_test.go:45`. No stale call site remains.
- **F4:** every early return after `noticeFailures.Fail` in the quiet-finding path now sets `unreadQuiet[slug]`. Those are the child, pause, driver, agents and agent-end reads at `runnotice.go:220-317`. The two other `Fail` calls are the state read at line 194, where `severeHalts` fails on the same read anyway, and the revive at line 413, which is not a finding read.
- **F3:** every `keep(...)` call site at `runstall.go:171`, `179`, `193`, `208` and `238` feeds the `unread` return. `severe.go` skips those kinds in the chase loop, so idle, overrun, gate and verify are all covered.

Calls made:
1. Grep for `TimingMedians`, `timingMedians(`, `readRunningStalls(` and `overrunBound(` across `internal`, to check every F10 site.
2. Grep for `noticeFailures.Fail`, `unreadQuiet` and `keep(`, because my context lacked a whole-file list of failure sites in the notice path.
3. Grep for `Severe.*` seam assignments and `writeRecord(` in test files, to find leftover stand-ins for F1 and F2.

No throwaway repositories created.
