```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 and F2 proposals the fixer applied as the review wrote them.

no findings

- F1: the changed preamble `outcome` and the README `Outcome:` line still match word for word. Both still open with `open;` and keep the closing clause. `status: open` is unchanged, so `cmd/lym/researchpreamble_test.go` still passes; the fixer's gate run passed it.
- F2: I checked the new comment, "rebinds the state to a new strand or ends the watcher, so the cursor stays and nothing is saved after it", against each path in `restart.go` where `restarted` is true:
  - **Failed restart:** it saves inside the restart and ends the watcher, so the comment holds.
  - **Followed restart:** it rebinds the strand and returns before `w.cursor = next`, so the comment holds.
  - **Dropped restart with the same strand:** the comment names neither outcome for it, since it neither rebinds nor ends the watcher this tick. The cursor still stays and nothing is saved after it, and the review says the next tick ends the watcher. The old comment had the same gap, so the fix did not make it worse. Under the rubric this is not a finding.

Tool calls: none. My context already held every file I needed.
Throwaway repositories created: none.
