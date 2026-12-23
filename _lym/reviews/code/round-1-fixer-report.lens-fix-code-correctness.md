```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

- **Parent-tips rows:** I stepped all six through `ParentTipsRule` and `ParentTipsVerdict`, and each expected answer and relation matches. The `Ahead` row failed when its verdict branch was broken.
- **Up-to-date merge row:** both outcomes in the written record are up to date, so the verdict reads `AlreadyUpToDate` off the record. The row failed with `BothSidesAlreadyUpToDate` broken.
- **Replay refusal literal:** it matches the text of `RefuseUnsupplied`, and the row failed when that text was changed.
- **Removal driver:** no `TestRefuseRemoval` row sets `LocalMode`. `RefuseRemoval`'s only change here is in what the driver passes it.

I made no tool calls; the context held everything this lens needed.
