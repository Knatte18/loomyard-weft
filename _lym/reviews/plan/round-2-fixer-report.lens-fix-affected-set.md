```yaml
lens: fix-affected-set
outcome: reported
```

Task: check, under the fix-affected-set lens, that the fixes for F15–F18 cover every member of each affected set.

Findings left unchecked: none.

no findings

- F15: all three fetched parts are checked before any consumer uses them, including parts whose steps are skipped.
- F16: the plan states the probe's behaviour only in cards 6 and 8, and both carry the annotation.
- F17: every card 9 row that reaches the probe is in the tier1 test, and the tier0 rows stop before `Install`. Card 8's fake probe stands for the module's own `RunProbe`, which `PATTERN-test-stand-ins` allows.
- F18: no card still relies on a commit message to reach the change description.

Tool calls (2 of 6):
- grep of `_lym/plan/[01]*.md` for probe and fake mentions: cards 10 and 12 were not in my context.
- grep of `_lym/plan/[01]*.md` for tar, part and change-description sites: cards 1, 3, 10 and 12 were not in my context.
