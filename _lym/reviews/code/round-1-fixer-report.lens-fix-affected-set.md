```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each finding's own search over `_lym/landing/summary.md` and check the fix covers every site.

No findings.

- **F1:** the grep for `bound|gain|warm|9 to 11` finds the "local figures bound the gain" claim only at the old Design decisions bullet, now lines 34–35. Line 33 ("from which a warm tree can be judged") and lines 1–5 agree with the rewritten bullet. No other site states a gain bound.
- **F2:** the grep for `sent|13|restore|src/` finds three sites that touch the restore inference:
  - Line 21 carries the corrected src/ claim.
  - Lines 24–26 carry the corrected test-project sentence.
  - Line 24 is conditional ("a restore that needs a package absent from the sent set"), so it states no unsupported cause.
  - The table row at line 14 says only "13" and "restore failed", which is consistent.
  - The Design decisions bullet at line 32 says only "restore of the test projects fails first", which is also consistent.
- **Left unchecked:** whether the 11.4 s rerun had restore up to date. Line 34's "9 to 11 s … restore already up to date" spans both Neve runs, and the review verified "up-to-date" only for the 9.09 s run. This is the review's own wording, not something the fix introduced, so I raise no finding.

Calls made:
1. `grep -n -i -E "bound|gain|sent|13|restore|9 to 11|warm"` on `summary.md`, to rerun the finding searches over the edited file.

No throwaway repositories created.
