```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out (fix-proposal lens).

1. **MEDIUM**, `contracts/orchrole/role-slack.md:22` (F7, "such as a landing line").
   The proposed example uses the one name the role gives to a line that does reach the operator.
   `contracts/orchrole/orch-role.md:259-260` says "A motif run's landing line … Put it to the operator", while the changed text says a landing line "is not meant for the operator: it stays in your pane".
   The ordinary report that asks for nothing is called the "landing notice" (`orch-role.md:250-253`), so that wording avoids the clash.

2. **LOW**, `_lym/landing/summary.md`, the "No offer every tick" bullet (F1): "An offer goes out again only once one of its entries changes, its body, labels, `depends_on` or park included."
   With F1's carry-over, a park brings no offer, because a parked entry is not planned.
   Lifting the park restores the recorded fingerprint, if the unpark leaves the stored record identical (I did not verify that), so no offer follows either.
   The case: an offer is mailed, the entry or an ancestor project is parked before the orch acts (so the orch leaves it), and the park is later lifted. The draft is never offered again.
   Before F1, the pruned slug was mailed again.
   The reviewer's fix asked for this no-remail behaviour, so the stale part is the "park included" wording, not the code.

No findings on the other proposals:
- F2: the narrower project rule follows `dispatch`'s level read.
- F3: the new wording keeps the existing `depends_on`.
- F5: the description validator accepted `one-way`.
- F6: the narrowed assertion was red-checked.

Tool calls:
- `grep` over `contracts/orchrole` and `internal/boardengine`: other uses of "status line" and "landing line", and park handling, none of which my context held.
- `Read` of `orch-role.md:240-267`: the sections around those hits, which my context lacked.

No throwaway repository created.
