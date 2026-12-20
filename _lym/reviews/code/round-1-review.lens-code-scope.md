```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points and added entries it builds (code-scope lens).

**Per decision → changes that build it**
- G1, fold per-test and per-subtest hub, pair, repository and worktree builds into a few ordered flows that build each once: C1, C2, C5, C6. Only one `hubforge.CopyHub` and one `hubforge.AddPair` remain in the package (`parity_test.go:419-420`). The other tests use `t.TempDir` locations and no git. Built.
- G2, reuse one fixture where each step resets only the state it asserts on, and a failed step ends the flow: C1, C4, C7. Each step seeds its own status or holds its own lock. The `if !t.Run(...) { return }` loop is kept (`parity_test.go:445-449`). Built.
- G3, keep every rule the deleted tests checked: C5. The stale-stamp step's assertions match the deleted test's assertions (`parity_test.go:227-238` against the deleted `stalestamp_integration_test.go:555-566`). C6 keeps every assertion of `seedBattenRefusedOutsidePrime`. Built.
- G4, change no production code beyond what a shared fixture needs: the diff touches only `_test.go` files (diff stat). Built.
- G5, report a fold that sheds little: does not apply, since processes and git calls fall from 329 to 167 in `lym gate report`.
- G6 (Measure), processes, git calls and top-level tests before and after: `_lym/landing/summary.md` has the table 329/329/18 → 167/167/17. Before is the tier-2 baseline in package_costs (329). After is the passing call 1797753058907384065-403769 on septim at 08:51:01, after tip 95db7fb (08:50:17). The current tree has 17 Test functions besides `TestMain`. Built.
- Added entry A1, repeat once after a farm build fault: call 1797752687475782376-303682 discovered 0 tests (the build fault), and call 1797752882246041104-364931 was the repeat. Followed.
- Added entry A2, one more call on the fixed tip: call 1797753058907384065-403769, 69 passed and 0 failed, on the tip. No later tier-2 call exists. Followed.

**Per change → what it traces to**
- C1, `parityPair`, the `parityFixture` type and the scenario setup that builds one pair and writes its seed (`parity_test.go:51-61`, `:419-429`) → G1.
- C2, the loom-side steps drop their per-step `AddPair` and seed and drive `f.cwd` and `f.location` → G1.
- C3, the `holdRunLock` helper (`parity_test.go:95-106`), used by the loom busy step, the batten busy step and the folded stale step → G1. The fold put three copies of the same lock block into one file, so the helper is forced by the fold.
- C4, `seedLoomStatus` now takes a `*lymcwd.Location` → forced by C1, since the fixture already holds the resolved location.
- C5, the stale-stamp test becomes the step `staleStampReconcilesBeforeALoomRecipeArms`, and `stalestamp_integration_test.go` is deleted → G1, G3.
- C6, `seedBattenRefusedOutsidePrime` uses the fixture pair instead of `AddPair("seed-here")` → G1.
- C7, the step reorder: stale-stamp first, lightweight-wiring last → G2. The fold forces it, because the steps now share state (commit 41491ad's message).
- C8, the rewritten file header and doc comments of the steps and the scenario → forced by C1, C5 and C7. The old text said "fresh pair", "each step addresses its own pair" and "first writes the seed", which the fold made false.

**Findings**: none. Every change traces to a goal point or is forced by one, every goal point and added entry is built, and no commit carries a `Pattern-Departure:` trailer.

Tool calls: none. Everything came from inherited context. No throwaway repository was created.
