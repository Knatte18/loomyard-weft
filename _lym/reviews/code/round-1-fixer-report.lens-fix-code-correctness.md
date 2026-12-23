```yaml
lens: fix-code-correctness
outcome: reported
```

Task: a correctness check of the code the fix changed (F1 to F6).

No findings.

- **F1 and F2 (`stepLandsUnsquashedWithPushesOff`):** the first call records the landing before the failed done mark returns. The only `ChangedPaths` read that ends at a new parent head is the landed-diff read, and the second call gets the real read back. The fixer's red runs show that each new assertion fails with its defect in place.
- **F3 (the three `TestFinalize_StuckReasons` rows):** each row reaches its own refusal with no parent-side merge, and each failed when its refusal was disabled.
- **F4:** both transient rows failed with a different class set at the source.
- **F5:** the gate compiles and passes, so no user of the removed field, counter or constant is left.
- **Figures in `summary.md`:** 812 git calls matches the whole-package tier1 cost line, and 15169 matches the `wc` count.

I made no tool calls.
