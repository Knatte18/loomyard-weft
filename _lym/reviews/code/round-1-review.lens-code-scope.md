```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision it builds (code-scope lens).

**Per change**
- **C1: the `#()` job assertion and the `reed_no_jobs` variant are removed.** `typinglag_linux_test.go` diff hunks at old lines 86–97 and 105–109. This builds Goal point 2, "rewrite the test to measure typing lag against the status bar as it is now", and the Added-after-Discussion entry, which names both removals.
- **C2: the helpers only C1's removed code used are removed.** These are `statusLines`, `statusJobPattern`, `statusFormats` and `setStatusFormats`; the `var` block collapses to the lone `privateModePattern`. Diff hunks at old lines 9–25 and 35–55. Forced by C1.
- **C3: the doc comment's case list drops "the status line's `#()` jobs removed" and adds "Each reed case draws the status bar as reed pins it."** Diff lines 64–66. Forced by C1, which makes the old wording stale.
- **C4: the marker changes from `//lym:only darn-write` to `//lym:only darn-write finalize`.** Diff line 78. This builds Goal point 4, "remove the test from the finalize key's skip list, so it guards again", and the Added-after-Discussion entry ("adds finalize to its //lym:only marker"). Two pieces of code I read confirm the mechanism:
  - `internal/gatecore/marked.go` `PartitionOnlyTests` holds back a test only when its keys lack the call's gate.
  - The hub's gate config lists `finalize: {tiers: [0, 1, 2, 4], scope: all}`, and tier 2 is this test's `tiergate.Require` tier.
- **C5: the comment "It runs only by hand." becomes "It runs by hand for the study, and before a change lands so a break in its setup shows."** Diff lines 73–74. Forced by C4.

**Per decision**
- **Goal 1 (decide from the code whether dropping the `#()` job is intended):** no code change, by design. The decision is stated in commit c3b255c67's message and Root-Cause trailer and rests on 59ce71b62 and `TestStatusFormats_RunNoJob` (`internal/reedengine/bar_test.go:161-171`). The tier 2 run's logged `status-format[0..3]` lines hold no `#()` job, which bears it out.
- **Goal 2 (rewrite the test if the drop is intended):** C1, C2 and C3.
- **Goal 3 (restore the job if not):** not taken, correctly, since Goal 1 found the drop intended.
- **Goal 4 (take the test off the finalize skip list):** C4 and C5.
- **Added after Discussion, "No test seam: TestTypingLag is rewritten to the bar reed has had since 59ce71b62":** C1, C2 and C4. The diff touches only `docs/research/reed/typing-lag/typinglag_linux_test.go` (diff stat: 1 file) and changes no production code, as the entry requires.

**Findings:** none. Every change traces to a goal point or the added entry, or is forced by one, and every decision is built. No `Pattern-Departure:` trailer is present, and none is needed.

Tool calls: none. Throwaway repositories created: none.
