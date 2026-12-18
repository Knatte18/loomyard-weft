```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code changed for F1, F3 and F5.

**Finding (LOW)**: `battenWatchedInStep` through `ParentOrchHeld` leaves one narrow case of F1 open.
- **Setup:** the pair's parent beam B holds no orch strand. B's parent beam A records a strand that reed still holds. The prime records none.
- **Change:** A's pane dies, so reed keeps the strand but it is no longer live.
- **Pass:** `markBattenWatched` walks with `OrchLive`, skips A, reaches the prime, gets "not recorded" and would remove the marker.
- **Listing:** `HoldsStrand(A)` is still true and the marker is still present, so it reads in step. `childDriving` stays true, no probe pass runs, and the Go driver reads the old `Watched` until the next status write.
- **Already disclosed:** the doc comment of `ParentOrchHeld` and the change description both state this limit. It needs a beam chain at least two deep and a prime with no orch.

Nothing else is wrong in what I traced:
- **Marker content:** pid, `BattenDir(prime, slug)` and `NameRunShed` match what `markWatched` writes.
- **Marker errors:** an absent marker answers `!watched`, a present one while unwatched answers false, and a read error reaches the new warn episode without failing the listing.
- **Disagreement the other way:** when the file walk and the probed walk differ otherwise, the run keeps its probe passes, which is the safe direction.
- **Callers:** the one caller of `childDriving` and the references to the renamed `HoldsStrand` are updated.
- **Test:** the `unsynced` row fails with the marker check removed, as the parent's red-check run showed.
- **F5:** the change is only the wait-reason string.

No tool calls made and no throwaway repositories created.
