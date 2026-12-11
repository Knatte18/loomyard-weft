```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F2 and F3 change set.

Findings whose set I left unchecked: none (F1 is `decision`-class and the fix did not touch it).

no findings

- F2: the index entry and its outcome line moved together to the end of `## gate`, and no doc or the change description refers to the study by its old heading.
- F3: the only lowercase `septim` left in the report is the quoted `farm:septim` gate output at line 35. The README's other lowercase hits are file slugs and task names.

Tool calls:
1. `grep -rnw septim` over the report, the earlier study, the index and `_lym/landing/summary.md`: my context did not show every lowercase occurrence in them.
2. `grep` for the study's name and the `languages` heading over `docs` and `_lym/landing/summary.md`: my context did not show all cross-references.
