```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the set-premised findings.

Findings left unchecked: none of the set-premised ones (F2, F3, F4, F6, F7). F1 and F5 are single-site, though I also searched for other statements of F1's hold order.

1. **LOW: `_lym/landing/summary.md`, "## Tests" list (changed by F1, F2, F3)**
   - The list "`TestGoDriver_Settle` gains these rows" still names only the six earlier rows.
   - It omits the three the fix added: the pause held before the on-disk build is read, the hand-over that cannot be recorded, and the unreadable settle records.
   - The fixer edited this file in other places (the amendment-row bullet and the blast radius) but not this list.

2. **LOW: F4's set, the `handOverOnNewerBoardCopy` doc, the newer-copy paragraph in `internal/sheddriver/doc.go`, and summary "Bounds"**
   - F4 was about these lists of hand-back cases being incomplete. They still omit one: a hand-over whose record cannot be appended also hands back (`handOverTo`, the `AppendSettleRecord` failure branch).
   - The `handOverTo` doc states it, and the summary mentions it only under "Design decisions".
   - The `doc.go` paragraph reads "On it the driver hands the run over … It hands back instead when …", so a reader would take its cases as complete.
   - This omission predates the fix, which did not make it worse.

Nothing else turned up:
- **F6:** since the review base, the only loosened assertion in the three changed test files is the amendment-target row.
- **F7:** the packages changed since base are `shedarbiter` and `sheddriver`, both covered by `shed`.
- **Other descriptions:** my searches found no further list of the newer-copy hand-back cases outside the three places in item 2.

Tool calls:
1. `git grep` for newer-board-copy wording, to find other sites describing the hand-over (my context had only the `sheddriver` ones).
2. `git grep` for pause/hand-over and `AmendmentTarget` wording, plus a diff stat. The output was too large to be useful, and my context had no repo-wide view.
3. A diff stat since the review base and a narrower `git grep`, for the full set of changed files and doc sites.
4. Removed lines in the test diffs since base, to check for other loosened assertions (my context had no base diff of the tests).
