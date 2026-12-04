```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's edits to `_lym/landing/summary.md` for consistency with their surroundings.

Findings:

1. **LOW**: the `Design decisions` bullet "The warm tree is not built…" (changed text: the first bullet; third bullet rewritten).
   - The rewritten third bullet says a warm tree's saving "stays unmeasured until a farm run reaches the build".
   - The first bullet says "that fix's own proof run on the farm gives the .NET farm time from which a warm tree can be judged". The two agree.
   - The title line says "no farm build time to justify one", and the intro says the time "cannot be measured". These also agree with the new bullet.
   - This is a note, not a defect.

2. **LOW**: the table row `Local, after the farm failure | Neve | 11.4 s` and the bullet "9 to 11 s".
   - The bullet's "9 to 11 s" is the rounded span of 9.1 s and 11.4 s. The table's 11.4 s rounds to 11, so they agree.
   - The new bullet says "with restore already up to date and the build outputs present".
   - The review cites `All projects are up-to-date for restore.` only for the 9.09 s run. The 11.39 s run was a gate rerun, and the review does not say whether its restore was up to date.
   - The "up to date" qualifier therefore covers both runs on evidence for one. This was already the premise of the proposed fix text.
   - Nothing in the file contradicts it, but the evidence for the 11.4 s run is unverified.

No finding on the restore edits:
- The `src/` bullet ("which reference no package, restored in 0.40 to 0.41 s each") matches the review's `401 to 411 ms`.
- The test-project sentence matches the loopback sentence that follows it. "Every farm run of the same tree stops at that step" still follows.
- The `NU1301` bullet is unchanged and does not conflict with the "not known" wording.
- The paragraph and bullets use the same "sent" terminology. The table's `Packages sent | 13` agrees with "the 13 sent".

Throwaway repositories created: none.

Tool calls made beyond the context: none.
