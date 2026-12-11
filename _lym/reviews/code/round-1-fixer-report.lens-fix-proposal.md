```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out as proposed (F2, F3).

No findings.

- F2 (index entry moved to `## gate`): the preamble rules in `docs/research/README.md` say only "grouped by topic" and set no order within a heading. The entry and its outcome line moved intact, and `## languages` still holds `typescript-hub-trial`. The only other mention I found, line 9 of `_lym/landing/summary.md`, says the change lists the study in the README and does not name `languages`.
- F3 (`septim` → `Septim`): the one lowercase `septim` left in the report is the quoted `farm:septim` at line 35, which the proposal rightly keeps.

Throwaway repositories created: none.

Tool calls:
1. Read lines 1-40 of `docs/research/README.md` and grepped the report for `septim`: my context lacked the index's grouping rules and a post-edit search for the name.
2. Grepped `_lym/landing/summary.md` and `docs/` for references to the study: my context had not shown the summary or cross-links.
