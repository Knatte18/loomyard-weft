```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the two proposals the fix carried out as proposed (F1 and F2).

no findings

- **F1:** `if !t.Run(...) { return }` is sound. `t.Run` returns true for a passed, skipped or filtered-out row, so only a failed row ends the table. No assertion is loosened, and the added doc clause matches the behaviour and the pause table's wording.
- **F2:** The replacement sentence compares no before and after wall times, so it needs no before figure. The package runs I saw took a few seconds in total (3.7 s and 5.1 s), which does not contradict "costs little time". Nothing else in the summary depended on the removed 5.1 s figure.

Tool calls: none.
