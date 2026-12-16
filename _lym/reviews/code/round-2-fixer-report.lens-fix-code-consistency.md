```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F4 change set against its surroundings.

**LOW — stale sibling: `LeftoverHaltedReview` doc.**
- Changed text: the sibling `LeftoverCancelled` doc in `internal/dobbyengine/leftover.go:33` says "The run's batten record goes with the pair."
- The `LeftoverHaltedReview` doc (`internal/dobbyengine/leftover.go:37-39`) says only "removes it as a landed review's pair is removed."
- After F1, a halted review's batten record is also deleted with its pair, which a landed review's removal does not do. That text is now incomplete.
- Its twin in the pattern's leftover bullet (`pattern/PATTERN-pair-remote.md:~129-131`) also omits that the halted review's record is deleted.

**LOW — `internal/pairteardown/doc.go:113`.**
- The "Batten follow-up" section still opens "A removal leaves the batten run record of the pair's slug standing."
- The line the fixer added right after it (`doc.go:117`) now contradicts that for the cancelled and `DropRunRecord` cases. The cancelled-record deletion already contradicted it before F1, so this is a small gap.

**Stale test names and comments (LOW).**
- Consistent with the fix: `RemoveCancelledRecord_` as the subtest prefix (`removalseams_integration_test.go:51`), the file header comment at line 4, and `removeCancelledErr` with its comment (`teardown_test.go:113`, `500`).
- They name only the cancelled case, while the new rows delete a running record. This is cosmetic, and I report it only as a leftover.
- The file header at `removalseams_integration_test.go:4` still says "the deletion of a cancelled run's record".

**Sets checked, no gap.**
- The grep for `removeCancelledRecord`, `removeCancelledRunRecord` and `RemoveCancelledRecord` shows no remaining production reference. The teardown and export test seams were all renamed.
- A grep of `internal/pairteardown/` shows `Request.DropRunRecord` is set only in `tearDownLeftover`.

**Sets I left unchecked.**
- F4: other `PATTERN` entries or docs that repeat the "neither happens while batten's run is running" clause.
- F1: other callers of `Teardown.Run` that might need `DropRunRecord`, such as a halted-review path outside `tearDownLeftover`.

Calls made:
1. Grep for the old names and "cancelled run record" across the repo, to find stale references.
2. Grep of the pair-teardown docs and pattern for "run record" and "batten record", to find sibling wording.
3. Read of `leftover.go:25-45` and the pattern's leftover bullet, because my context lacked `LeftoverHaltedReview`'s doc and that bullet in its current text.

No throwaway repositories were created.
