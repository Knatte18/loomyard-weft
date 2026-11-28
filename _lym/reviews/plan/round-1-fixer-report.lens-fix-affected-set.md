```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. For each set-premise finding I reran its search and checked that the fix covers every member.

**Unchecked list:** F3, F6, F8, F10, F11, F12, F14, F16, F17, F18 and F19 were left unchecked. Each concerns one site, not a set, so my lens has no search to rerun for them. F2's set of failing reads was checked only against the review's list, not by a fresh search.

**Findings**

1. **MEDIUM** — Card 5 Intent, the F7 change ("the engine fills the kept reason from `teardownLockHeldReason` … so the core repeats no engine text"), and card 4 Intent, its matching sentence.
   F7's set is "engine-only names that the moved wording needs". The fix covers `teardownLockHeldReason` and `cleanupSweepRerun` in cards 4 and 5, and `originRemoteName` in cards 1 and 2. Three other texts that moved rules now produce still spell `originRemoteName`:
   - card 5's "A code store with no origin returns today's `SkippedReason`" (`cleanupremotewarp.go:61`, `"no remote sweep attempted: the warp repo has no %q remote configured"`);
   - card 5's `RemoteWarpEntries`, which now builds each entry's `Error` from runner-kept facts, including the non-refusal delete text `"delete leftover task branch %s on %s: %v"` with `originRemoteName` (`cleanupremotewarp.go:211`);
   - card 4's remote pre-check skip reason, which spells `originRemoteName` (`cleanup.go:118-121`). The card says it is "set once per verb" but not who builds the text.

   No card says whether the engine builds these texts or the core gets the remote's name as a fact. So the implementer may again repeat the literal in the core, which is the defect F7 names.

**Covered sets**
- **F1:** every `pushOwedArchiveTags` and `pushLocalArchiveTags` caller is covered: `pendingteardown.go:111`, `cleanupremotewarp.go:172`, and the calls inside `remoteteardown.go` that card 2 deletes.
- **F5:** the only readers of `out.archive` outside `remoteteardown.go` are `remove.go:373` and `cleanup.go:284`, and both are covered.
- **F9:** the callers outside the remove path are `pairparts.go:18`, `pendingteardown.go:101` and `:106`, and `destroy.go:1407`, and all are covered. The other hits are inside `remove.go`.
- **F13:** the callers are `destroy.go:832` and `:851` plus `cleanup.go:100`, which card 4 owns; all are covered.
- **F15:** every comment that names a deleted symbol is either that symbol's own doc comment, which goes with it, or is already covered: `export_test.go:694-696` belongs to the deleted `ArchiveWeftTipForTest`; `prune.go:23`, `pairbranch_archive_integration_test.go:24`, `remove_archive_integration_test.go:81` and `:96`, and the `archive_integration_test.go` header are all covered.

**Tool calls**
1. Grep for the callers of the push helpers (F1), the readers of `out.archive` and `weftArchive` (F5), and the callers of `primaryWeftBranch` (F13). My context held only the review's cited lines, not a full search.
2. Grep for the callers of `inspectPair`, `refuseWhenNothingRemains`, `refusePrimeSlug` and `branchPartRemains` (F9), and for uses of `originRemoteName`, `teardownLockHeldReason` and `cleanupSweepRerun` in the files the cards move rules from (F7). My context lacked a full search of those names.
3. Grep for comments naming the symbols cards 1 and 2 delete (F15). My context lacked a search across the whole repo.
