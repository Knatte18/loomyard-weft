```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the fixed decision record and support log still agree with their own sibling decisions, criteria and log lines.

1. **MEDIUM.** Decision record, D3: the `internal/boardengine` skip-cases bullet against the D3 acceptance criterion.
   The skip cases now become rows of D5's tier1 writer flows, but the unchanged D3 criterion still says "each family D3 names has tier0 table rows, or D8's map records it as folded, with the reason."
   A flow row at tier1 is neither, so the criterion has no way to pass the family the fix just placed.
   Evidence: D3 says the cases "become rows of D5's concurrent-writer flow or its push and replay flow"; D5 lists those flows as "`internal/boardengine`, tier1".

2. **LOW.** Support log, Round 1 entry against Turn 3's "interactions 6" line.
   The Round 1 entry lists the Turn 3 resolutions it replaces (F1, F3, F6, F7) but leaves out F2.
   F2 replaced interactions 6's resolution, which still reads "D8's map names the absorbed top-level tests; D6 criterion per test".
   D8 and the D6 criterion now name each top-level test, subtest and table case.

3. **LOW.** Decision record: the D5 `internal/creelcli` bullet against D4.
   D5 says "The cross-hub post and read step and the `hubs` steps take the second hub `addHub` copies today."
   D4 says the rig "holds no helper that builds a hub or a repository: each flow calls `internal/hubforge` … itself", and `addHub` is such a rig helper (`hubforge.CopyHub` inside it).
   A plan writer could read D5 as keeping `addHub`.
   The bullet should say the step copies its second hub itself, as `addHub` does today.

4. **LOW.** Decision record, D3 rationale against the rewritten D3 body.
   The rationale still says "these are the families where a test drives a whole loop, socket or git cycle to prove one decision."
   D3 now also lists folds of functions that are already pure and table-tested, such as `afterOwnerPush`, `Registry.Check` and `FabricReplay.Apply`, and an `internal/creelcli` entry with no family at all.
   The rationale fits only the moves.

I made no further tool calls and created no throwaway repository.
