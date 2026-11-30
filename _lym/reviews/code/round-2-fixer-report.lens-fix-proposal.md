```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (option a, as partly carried out in 829c80027) for concrete cases where the cuts or the verdict-loop fold are wrong or break something.

no findings

I checked these:
- Each of the five deleted `TestRecordsReplay` subtests has a holder, and the fixer's broken-code runs showed the holders failing. The assertions the holders no longer make are named in the `Loosened-Check` trailers.
- `TestRecordsReplay` still exists, and its seam subtest is intact.
- `checkVerdicts` keeps the subtest names. Its `DeepEqual` is no looser for the five folded loops: their types are strings, or were already compared with `DeepEqual`.
- No `.go` or PATTERN reference to a deleted subtest turned up in the paths searched.

Tool calls:
- One `grep` for references to `TestRecordsReplay` and the replay test file across the code and PATTERN files, and for uses of the replay file's helpers. The context had no search of those references after the cut.
