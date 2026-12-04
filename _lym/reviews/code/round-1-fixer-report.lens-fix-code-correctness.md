```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's changed text (docs-only commit 91604676b and the `_lym/landing/summary.md` edits) against the run records. The fix changed no code, signature or test.

**Findings**

- **LOW.** Changed text: `docs/research/farm-csharp-offline-proof.md`, `## The package the change adds`, the new first paragraph.
  - **Summary:** "The farm record" in the untouched text below it is now ambiguous.
  - **Evidence:** the new paragraph introduces an earlier farm record, `20261204T083801Z-tier2-2011306`, and calls the passing one "the later farm record". The text after it still says "The farm record's `sent_dependencies` holds both `…@17.12.0` and `@17.14.1`" and "The farm received fourteen packages in all". The earlier farm record also has `sent_dependencies`, with thirteen packages and no 17.12.0.

**Claims that hold against the records**

- The earlier record ran on `septim`, failed all three test projects with `NU1301`, and started at 09:37:47+01:00, before `83c515604`'s commit time of 10:29:27+01:00.
- Its `sent_dependencies` has thirteen entries and the later record has fourteen. The only addition is `Microsoft.TestPlatform.ObjectModel@17.12.0`. This disproves the review's "unverified" statement that the earlier record lacks the field, and the fixer's text matches the records.
- The hub's HEAD, `93bbb45`, dates from 2026-11-03, so no hub commit falls between the two farm runs.
- The local log supports "found every project up to date for restore".
- The summary's "failed with `NU1301` before `83c515604`, succeeds after it" matches both records.

**Tool calls**

- `git log -3` on the `lym-csharp` hub: my context lacked the hub's commit times, needed to check that the hub's commits did not change between the two farm runs.

I created no throwaway repositories.
