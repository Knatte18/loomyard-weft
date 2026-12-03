```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's own search (every batch leave-out rule that should be pure and tested at tier 0) and check that the fix covers every member of the set.

Findings left unchecked: none (F1 is the only finding).

**MEDIUM**: the `_lym/landing/summary.md` Design decisions section, where the bullet "The batch's take, judge and bisect rules live in `internal/landingshed`, which has no tier 0 table tests of them…" was removed.

The fix moves only the judge rules. Take (`takeBatch`/`stands`/`atEntryHead`: live owner, pause cover, moved head, seams that cannot be built) and bisect (`bisectBatch`'s passing/failing/budget/unjudged decisions) still mix reads with decisions and gain no tier 0 table. With the bullet gone, the description no longer records that they were deferred.

Evidence:
- Round 1's F3, which round 2's F1 carries, names the set as "the change description defers moving the batch take, judge and bisect rules out of landingshed" (`_lym/reviews/code/round-1-review.md:23`).
- Its "Build it here" choice, and round 2's `fix`, cover only `judgeMember`. The reviewer's "drop the deferral bullet" therefore also drops the disclosure for take and bisect.
- The new bullet "A pure rule for leaving a batch member out … a tier 0 table test has a row for each cause" reads as covering every leave-out cause. The causes listed earlier in the same file include "paused, moved or orphaned after the batch was taken" and "seams that cannot be built". Those are decided in `stands`/`takeBatch`, not in `memberMayLand`, and have no row. A failed judging read has no row either.

A smallest remedy is to keep a narrowed deferral bullet for the take and bisect rules, and to word the new bullet as covering the causes `memberMayLand` judges.

Within `judgeMember` itself the set is covered: fixer change, unreachable origin, ended, stopped and owned-elsewhere entries, task branch behind origin, parent elsewhere, land blockers, run owned elsewhere, GitHub on disk, and pull request open or halt each have a row.

Tool calls:
1. Grep of the `leftOut` sites, `leftOutMemberSlugs` and summary mentions: my context did not show the post-edit summary lines together with the member slug list.
2. Grep of round 1's review and fixer report for F3: my context held only round 2's review, not the original set F1 carries.

I created no throwaway repositories.
