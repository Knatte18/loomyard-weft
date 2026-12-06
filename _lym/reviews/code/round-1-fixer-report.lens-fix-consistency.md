```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix for F1–F3 against its surroundings (fix-consistency lens).

**Finding 1 — LOW**
- Changed text: `docs/research/raddle/raddle-stencil-tune.md:305`, the size row of the `intake-under-full-autonomy` trial table.
- Summary: the original cell now reads `(0.73 times the landing)` but the trial cell still reads `(1.07)`, so the two ratios in one row are worded differently.
- Evidence:
  - The review's fix text says the trial cell "keeps `8,192 stated (1.07 times the landing)`", but the file's trial cell is `8,192 stated (1.07)`, without those words.
  - Row 292 (the `language-as-config` table) uses `1.25 times the landing`.
  - The direction is now the same in both cells (stated over landed), so the reader is no longer misled; only the wording differs.
  - The suggested edit is to change the trial cell to `8,192 stated (1.07 times the landing)`.

**Checked, no discrepancy**
- Link and path: no other file refers to the old path `docs/research/raddle-stencil-tune.md`. The only other mention is the README link at line 333, which the fixer updated to `raddle/raddle-stencil-tune.md`. The moved file has no relative links other than the in-page `#stencil-changes` anchor.
- Earlier-study mention: it now reads `raddle-split-quality.md`, which resolves because both files sit in `docs/research/raddle/`.
- PATTERN rules (`pattern/PATTERN-research-preamble.md`):
  - The preamble keeps exactly the five fields, and `status: acted-on` is allowed.
  - The index outcome opens with no status word, as the rule requires for an acted-on entry.
  - The report's outcome and the index outcome carry the same wording.
- Index list-item shape: `- [raddle-stencil-tune.md](raddle/raddle-stencil-tune.md)` matches the `- [name](path)` shape. The link text now matches the file-report neighbours.
- Description (`_lym/landing/summary.md`): line 55, "beside the earlier `raddle/raddle-split-quality.md`", is now true, and line 50's "1.07 … against the original's 0.73" now matches the report. No old ratio `1.37` is left in the report.

**Tool calls**
1. Read `pattern/PATTERN-research-preamble.md`, because the pattern's exact rules were not in my context.
2. Grepped the moved file for `](`, `../` and `docs/research`, and `PATTERN.md` for the pattern entry, to find remaining cross-references; nothing else was in my context.
3. Grepped the moved file for `1.37` and `0.73`, to look for stale ratios; the post-edit row wording was not in my context.

No throwaway repositories created.
