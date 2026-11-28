```yaml
lens: fix-affected-set
outcome: reported
```

The fix covers every member of the review's sets, with one exception: under F8, card 11's own backstop `WriteLanding` still writes ledger landings on a hub with pushes skipped.

Sets I did not check:
- F13, F14: the set is the named test functions and criteria. I checked them against my context with no new search.
- F5: I checked the rewritten card references against my context only.

**MEDIUM: F8's push-skip set misses card 11's backstop.**
- Changed text: card 7 now says "`WriteLanding` as … a no-op under `pushSkipped`, since a hub with pushes skipped records no landing". Card 9 says that under `Deps.PushSkipped` the leader still writes the move mark and calls no `WriteLedgerLanding`.
- Problem: card 11's `queueBackstop` (`_lym/plan/11-fabric-lock-backstop.md:23`) still fills `WriteLanding` as `runpusher.RecordLanding` with no push-skip check.
- How it goes wrong: on a push-skipped hub, a leader that dies between the move and removing the mark leaves the mark standing. The next `lym fabric anchor` or `lym fabric pull --hub` then writes ledger landings, which `pushParent` never writes under push skip (`internal/landingshed/finalize.go:1045-1053`).
- Fix: card 11 should state the same no-op under push skip. Whether fabriccli can read the hub's push-skip setting is unverified.

**Sets that are fully covered:**
- **F1 (seam markers):** 9 tests carry `lym:seam internal/landingshed#Deps`: `TestWire_DarnRecipe`, `TestWire_SamplerRecipe`, `TestWire_BeamRecipe`, loomcli's and battencli's `TestWire_EverySeamFilled`, `TestLandingDeps_EveryFieldPopulated`, `TestFullEnv_FillsEverySeam` and both `TestNilSeams_*`. Card 7's list names all 9, and card 9 points at that list. New card 8 adds only a func field, `DetachState`, so it needs no new marker.
- **F4 (parent lock takers):** the lock is taken at `parentguard.go:78`, through `guard.ensure` at `finalize.go:443` (`landUnderLock`) and `parentalign.go:277` (`parentMergeTip`), and at `fabriccli/anchordeps.go:567` (card 11). All are covered.
- **F9 (sentinel consumers):** only `shedverbs/step.go:410` maps `ErrLockedCheckRefused`. `shedverbs/run.go:60` maps only `ErrShedBusy`, so a restore refusal reached through `Run` still surfaces unclassified. Today's `LockedCheck` refusal behaves the same way, so the fix makes nothing worse there.
- **F6 (twin wording):** "fails to read" now appears only in card 7. Card 9's twin was reworded, and no other card still says a failed read lands alone.

Tool calls:
1. Grepped the `landingshed#Deps` seam markers across `internal` and `cmd`, to rerun F1's search per test rather than per file.
2. Grepped the parent lock's `Acquire` and `ensure` callers, to rerun F4's set of lock takers.
3. Grepped the sentinel consumers and the plan's "failed read" mentions, to rerun F9's set and F6's twin.
4. Mapped each marker line to its test function, because the grep gave only line numbers.
