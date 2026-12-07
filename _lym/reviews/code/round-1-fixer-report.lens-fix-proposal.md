```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 proposal (judge each side of a rename on its own) for a case where it is wrong or breaks something.

No findings.

- **Go and C#:** nothing changes. Checking each side's file separately gives the same result as the old all-files check, and `selfGlyphsHold` holds no id for either language. The C# part rests on the `ScopeGuard` contract and the summary; I did not read the alphabet code.
- **Python:** only the mixed-coverage pair changes, from reported to covered, which is what F1 asks for. A pair with one uncovered side is still reported.
- **`seen` and file-level findings:** both behave as before. A covered rename never entered `seen`, and `filesWithSymbols` still counts both of its files.

Tool calls: none.
