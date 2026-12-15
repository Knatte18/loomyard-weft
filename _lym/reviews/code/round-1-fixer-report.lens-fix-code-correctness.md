```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the change set. The change set is docs only (the report, the README entry and the change description), with no code, signatures or tests changed.

Findings:

1. **LOW** — Step 2 heading and text, `docs/research/area-trial-lyt.md`. The fix lists `glyph-demo-greet` among the starts that died before taking their first prompt, and gives only `glyph-demo-greet`'s darn (14:31:54).
   - The review's F3 fix names the same set, so the fix matches the review.
   - The step 1 text says `glyph-demo-greet` started unconfined with tenting off. A reader could take that for a contradiction, since the report never says the 14:31:54 tented start came later.
   - Evidence: step 1, "With `shuttle.tenting` off, `glyph-demo-greet`'s agent started unconfined", against step 2, "darn starts of `glyph-rename-format`, `glyph-demo-greet` and `glyph-closed-probe` (twice)".

2. **LOW** — Step 3 header and the "Gate test run" section. They say the two `lym gate report` calls "reused the earlier pass of `glyph-rename-format`'s tree". That rests on the reviewer's reading of `verify-1.log` and `verify-2.log`.
   - The fixer did not read those logs in this session. It copied the claim from the review's `fix` text.
   - The report states it as fact without marking it as taken from the review.

3. **LOW** — Step 3, "First run". The fix states "8 of 8 discovered tests passing, on `neve`", and that the session "ran the local tier at 13:50:51".
   - The 8 of 8 figure and the `neve` host come from the original report, not from anything the fixer re-read. The 13:50:51 time comes from the review.
   - Nothing contradicts them, but none was re-checked.

No wrong result, broken cross-reference or test passing with a defect in place. The changed README line matches the report's step verdicts: steps 1 and 2 green, step 3 red, step 8 listed. The shortened `summary.md` title passed `lym loom validate-description`. No mismatch between the report's step headings and the README or `summary.md`.

Throwaway repositories created: none.

Tool calls made: none. My context already held every changed file.
