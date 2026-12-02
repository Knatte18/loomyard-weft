```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixer's change set agrees with the sibling cards, criteria and cross-references it touches (fix-consistency lens).

no findings

I traced each change to its twins:
- **Card 3:** the two-process row moved to the tier1 test and `TestMain` joined **Edit:**. The tier0 estimate fell to 0.1 s, and the overview's budget line now says 0.1 s and about 1.3 s. The tier0 test still holds the dropped-record, settle and blocked-copy rows. The weakened invariant still fits the blocked-copy row and the overview's "a failed write of the ask copies fails that ask update" bullet.
- **Card 7:**
  - `nilLegal` is now under **Edit:**, and the Intent and the ImpactSummary both name it.
  - The F3 row uses `queueHub.enqueue`, now listed under **Uses:**.
  - The F3 row agrees with the kept-tip rule: the resume's task tip equals the earlier `MergeCommit`, so the kept tip stays. It also agrees with `settleLanding("")` → `FindLanding`'s squash fallback.
  - The protected-refusal row is gone, and the Intent cites the 2026-12-02 added entry that drops it.
- **Card 6:** the bounded list still gives the expected answer for every `TestFindLanding` row (merge, squash, no net change, never merged).
- **Cards 1, 2 and 9:**
  - `internal/shedrun/doc.go` is under **Edit:** in both card 1 and card 2, and card 2 gained the ImpactSummary.
  - Card 1 and card 9 both list `docs/overview.md` under **Extends:**, and their edits touch separate passages.
  - `internal/reportcli/doc.go` moved from **Uses:** to **Edit:** in card 9.
- **Card 5:** the new estimate matches the overview's 0.05 s.

Tool calls made: none. I created no throwaway repositories.
