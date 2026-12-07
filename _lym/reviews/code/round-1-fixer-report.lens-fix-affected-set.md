```yaml
lens: fix-affected-set
outcome: reported
```

Task: checked that each set-based finding's fix covers every member.

**Findings left unchecked:** none.

**Result:** no findings.

- **F1:** every row with `canonical` set (lines 87, 93, 99, 121, 128, 146) now has a draft that differs from it. Both `readCardFile` substring checks (lines 182 and 255) are anchored with backticks.
- **F2:** the scope-guard table now has rows for both the dotted module self glyph and the one-segment package self glyph.
- **F3:** my search of `_lym/landing`, `internal/planglyph` and `internal/planparser` found no remaining "five defects" count and no leftover copy of the old "named after the unit/module" cause. The original commit message states no count.

Tool calls: one `grep` and `git log`, to find leftover count or cause wording and the original commit message, which my context lacked. I created no throwaway repositories.
