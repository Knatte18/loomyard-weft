```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fix carried out (F1, F2, F4's fallback).

1. **LOW**: `_lym/landing/summary.md`, "Recorded tmux scenarios" bullet. F1's proposal to regenerate the recordings made this sentence false: "the window name `bash` where the old recordings had `tmux`, both from the machine that recorded them".
   - Evidence: `git diff main...HEAD` on testdata now shows the change in both directions. There are `+"@0 %0 bash"` and `+"@0 0 0 0 bash"` lines, and also `+"@0 %0 tmux"` and `+"@0 0 0 0 tmux"` lines replacing `-bash` ones.
   - The name varies from run to run, not only by machine. The fixer updated other parts of the summary but not this sentence.

2. **LOW**: `internal/creelcli/delivery_test.go`, F2's replay-backed delivery (`replayRunningStrand` and the `tmuxrec.PlayOutside` calls). On a non-Linux OS these now `t.Skipf`, where the stubbed versions ran everywhere.
   - Affected tests: the main `Strands` listing subtest, the `CreelHooks` mark subtest, the dormant and listing-failure subtest, and the three `.git`-breakage rows of `TestHubDelivery_SkipsAWorktreeThatNoLongerResolves`.
   - None of the `CreelHooks` or skip-log behaviour depends on the OS or on a live pane, but it is now unchecked on Windows.
   - The commit's `Loosened-Check:` trailer names only the prime strand's lost live assertion.

3. **LOW**: `delivery_test.go`, `runningStrand`. F2's proposal removes one stand-in, but carrying it out adds a hand-written reed record: `PaneID: "%2"` plus an own-window `Display`, picked to match the recording.
   - `PATTERN-test-stand-ins` says "A test never hand-writes another module's state, records, config or output" and "No change adds a stand-in this rule forbids".
   - It goes through `reedengine.SaveState`, like the older `seedReedStrands`, so this is arguable. The pane binding is still new in this change.
   - A change to how reed binds own-window strands would leave these tests passing.

I built no breaking case for the production side of F1's proposal. The generation fields in the listing match the probe's `session_id`, `pid` and `session_created`. A session with no panes clears harmlessly. F4's fallback sentence matches the gate failure the fixer saw.

Tool calls:
- `git diff main...HEAD` on the testdata, grepped for window-name lines: my context had not shown the post-regeneration recordings' diff against main.
