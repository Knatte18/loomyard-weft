```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings (fix-consistency).

1. **MEDIUM**: `report.md`, "The live hub's tmux server", bullet "The agents' scopes".
   - **Summary:** the rewritten cgroup sentences are contradicted by the unchanged last sentence of the same bullet.
   - **Evidence:** the new text says "the Konsole scope holding the server's tab scope gets one share among the 59 children of `app.slice`. The server's tab scope splits that share with any other tab of that Konsole". The next-but-one line still says "A plain tmux started from another Konsole tab sits alone in a scope of its own, at the same weight."
   - A tab of that same Konsole would be a tab scope inside the same Konsole scope. It would split the one share, not hold a share of its own beside it. The sentence holds only for a tab scope's level, or for a separate Konsole process.

2. **LOW**: the Verdict's cgroup sentence in `report.md`, and the third Findings bullet of `_lym/landing/summary.md`.
   - **Summary:** the F5 correction was made in the detail bullet only, and its two twins still compare the tab scope's weight directly with the agent scopes' weight.
   - **Evidence:** the report says "Its cgroup is a Konsole tab scope that it shares with `lym` processes using 1.8 cores, at the same CPU weight as each of the 24 scopes the agent panes run in." The summary says "Each of the 24 agent panes has a scope of its own at the same weight."
   - Under the corrected text, the level that competes with other `app.slice` children is the Konsole scope, not the tab scope.

3. **LOW**: `report.md`, "What this does not measure", bullet "Konsole's paint".
   - **Summary:** it still says the byte counts are identical, while the Verdict and "What the terminal sees" now say they differ in plain tmux's first case.
   - **Evidence:** "The bytes per key are the same under reed and plain tmux, so the paint should cost the same." The Verdict now says "1070 bytes under reed and 1070 to 1071 under plain tmux".

Outside the change set, noted only: Results says "the worst plain measurement had a median of 9.3 ms and a p99 of 216 ms". The run logs shown in context put those on two different measurements (9.29 with p99 175.63, and 216.08 with median 7.53). The new Verdict sentence "216 and 175 ms at load 42 and 43" matches the logs.

No further tool calls made, and no throwaway repository created.
