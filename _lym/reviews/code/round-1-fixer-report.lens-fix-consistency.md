```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1, F3, F4 and F5 change set against its surroundings.

**LOW:** `_lym/landing/summary.md`, `## What changes`, first paragraph. The inserted sentence sits just before text that now reads as contradicting it.
- The new line says a quiet key "caps that rate at one point over its own active time".
- Shortly after, the unchanged text says "Only the whole account's rate keeps the one-point bound: there it means what it says, that the window never ticked while the account's sessions ran."
- That older sentence means the floor, but beside the new per-key one-point cap, "only the whole account's rate keeps the one-point bound" reads as false.
- The code comments avoid this by naming the direction: `forecast.go` says "a key's share is never raised to one point", and `forecast_test.go` says "bounded below by one point".

I found no other disagreement:
- The rate rule matches across the `rateOf` comment, `doc.go`, `docs/reference/claude-accounts.md` and the `TestMeasureRates` comment.
- The retired-target warning matches the `LoadConfig` comment and the reference doc.
- My grep found no old name left over from the `machineAccountKeys` / `readMachineAccountKeys` rename.
- `docs/overview.md:525` and the `accountverbs.go:266` comment speak only of account keys in the account overview's warning row, which the fix did not change.

Tool calls:
1. `git grep` over `docs` and `internal/shuttleengine` for the rate wording, the retired-key wording and the old identifiers: my context lacked the sibling mentions outside the spans already read.
