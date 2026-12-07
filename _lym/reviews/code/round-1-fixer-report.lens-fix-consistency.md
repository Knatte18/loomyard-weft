```yaml
lens: fix-consistency
outcome: reported
```

Checked the change set (commit `3fec8e1e9` plus `_lym/landing/summary.md`) for agreement with its surroundings.

**LOW: the corrected scope cause disagrees with the records that name the old one**
- **Changed text:** the two scope-guard `gap` strings in `glyphchain_python_test.go`, and the `RefScope` bullet at `_lym/landing/summary.md:25`.
- **Problem:** they now say a Python self glyph gets no scope. `_lym/discussion/decision-record.md:26` still files [e]+[f] as "ScopeGuard/RefScope reading dotted module self glyphs as paths". Per the review, board note B5's Cause also says "a one-segment module such as `circle#` reads as a directory", which a follow-up task would act on.
- **Evidence:** `glyph.Python`'s `UnitPath` returns `ok=false`, so `refUnit` (`internal/planparser/targetdirs.go`) returns not-ok and `RefScope` gives no scope. The fixer's first break, made past that return, left the `shapes#` row passing.
- **Proposed change:** neither record is in the fixer's write surface. Name the stale cause in the fixer-report so the parent can correct B5. I did not read B5 itself; its wording comes from the review.

I found no other twin left unchanged. The row names, the `canonical` field comment and the other summary bullets still agree with the change.

Tool calls:
1. Searched `_lym` markdown for the old cause wording and showed the commit's stat; my context did not hold the decision record or whether the commit covered only the test file.
