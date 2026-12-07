```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for agreement with its surroundings (fix-consistency).

**LOW: the `PATTERN.md` index line changed under F8, but its background twin did not.**
- Changed text: `PATTERN.md:6` now reads "code only behind a declared kind, which a row names or, for a counter, a tier; one registry per concern".
- Stale twin: `pattern/PATTERN-language-table.md:3`, the same summary sentence, still reads "code only behind a kind a row names, one registry per concern".
- Same wording: the `Rule:` line under `## Kinds and registries` in that file still says "sits behind a kind the row names". The counter-kind bullet below it contradicts this.

No other findings. `farmdoc.go`, `docs/languages.md`, `docs/overview.md`, the `_lym/landing/summary.md` edits, `sources.txt` and the test comments agree with what I checked.

Tool calls:
1. `grep` for the old counter lists, the old pattern wording and the contract-test and helper names across the tree. My context showed only the edited sites.
2. `cat` of `pattern/PATTERN-language-table.md` and `pattern/PATTERN-test-stand-ins.md`, plus a `grep` of the docs. My context held neither background file.
