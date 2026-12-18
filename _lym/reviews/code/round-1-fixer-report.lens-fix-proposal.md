```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: challenge the proposals the fixer applied for F4, F5, F6 and F7.

**Findings**

1. **LOW** — `lymnet/peerengine/offer.go` `MakeOffer` calling `ensureUnmarkedKey` before `BuildOffer`. A refused offer now leaves a key behind.
   - Previously `BuildOffer` ran `checkPackages` before `ensurePeerKey`, so an offer refused for an invalid package made no key.
   - Now `ensureUnmarkedKey` runs first. `lym peer offer <peer>` against a hub with a bad package fails, but a key for that peer is already on disk.
   - The key is unmarked, so the cap on marks never removes it.
   - Evidence: `BuildOffer` order is `validateMachineName`, `checkPackages`, `Trusted`, `ensurePeerKey`. `MakeOffer` now runs `ensureUnmarkedKey` before all of these except the name check.

2. **LOW** — `lymnet/peerengine/pending.go` `ensureUnmarkedKey`. It now always writes the pending store.
   - `unmarkKey` returned early when no mark existed, with the comment "A machine that never ran discovery keeps no pending store".
   - `records.UpdateJSON` always calls `writeUnlocked` (`lymnet/internal/records/records.go:87`).
   - So `MakeOffer` now creates `PendingPath()` and its lock on a machine that never ran discovery. The gate passed, so no test pins this.

**Checked, no finding**

- **F4:** the `-test-peer` stand-in node in `lymnet/farmserve/peerservice.go:236` sets `UserID: 1`. The new guard does not break it. `Self` is not visible in the grep output (only line 236 matched `UserID`), so I did not confirm `Self`'s `UserID` there; that is a residual risk, though the gate passed.
- **F5:** the pattern change matches `packageNamePattern` in `lymnet/peerengine/offer.go`, and the gate passed.
- **F6:** `warnOnce` with a nil error is handled (`args` stays empty). A hub left out of an offer that was already approved is a behaviour change, not a defect.

**Tool calls**

1. A `grep` of `UserID` in `lymnet/farmserve/*.go`, plus a grep for `func UpdateJSON`. My context lacked the farmserve test status and the `UpdateJSON` write behaviour.

I created no throwaway repository.
