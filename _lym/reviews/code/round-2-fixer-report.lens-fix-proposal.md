```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the one finding the fixer fixed as proposed (F1, re-measure and correct the "halved" claims).

No findings.

- **Walk count:** "36 to 23" matches the review's count of 23 `Ensure*(` calls at HEAD, and the fixer's own grep gave 23. The three edited places (summary title, `docs/research/README.md`, report preamble) all state the same figure. The two untouched rows in the report's table (23 tests, 114 calls, 11.6 s) are a measurement of the base. The prose rule exempts that, so it is not stale.
- **Re-measured table:** the after rows are labelled `8f3fa1cc0`, which is HEAD when the fixer measured. The `a3876199d` method gave 97 on that commit with the same grep, so the 104 is comparable.
- **Unmet bar:** the summary says the 5 s target was not met and that no change was made toward it, so it claims nothing it did not do. The review itself marks its candidates as unverified and says to re-measure "whatever the outcome".
- **Floor claim:** the summary says the floor is the serial template build plus `TestEnsure_StaleWalk`. That is mild speculation, but the fixer's own 14.9 s run, with the serial test at 2.0 s, is cited beside it. It is not a stated bound the code contradicts.
- **Removed row:** dropping the "Slowest tier1 test" row avoids repeating the old `a3876199d` figures.

Further tool calls: none, since the context already held every file and result this lens needed. No throwaway repositories created.
