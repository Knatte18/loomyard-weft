```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the fix-code-correctness lens over the changed code.

**Findings**

1. **MEDIUM** — `internal/fabricengine/hubpull.go`, `runBoardPull`. The new `headOrEmpty` read before `Pull` can fail a pull that used to succeed.
   - The board action is always listed, and `Bolt.Pull` returns `"", "", nil` at once under `SkipGit` without opening the checkout.
   - The new pre-read of the HEAD runs before that early return. `headOrEmpty` returns an error for anything but `ErrNoCommits`, so a missing or unreadable board checkout under `SkipGit` now returns `Err` where the pull was a no-op.
   - Without `SkipGit`, a checkout that `Pull` would only skip, such as a missing one, can also fail before the call.
   - Fix: skip the HEAD reads when `env.sync.SkipGit` is set, or treat a HEAD read error as no growth instead of a pull error.
   - Unverified: whether a hub with no board checkout can reach `HubPullRule` in practice.

2. **LOW** — `internal/fabricengine/hubpull.go`, `runBoardPull`. When `Pull` succeeds but the HEAD read after it fails, the pull's `skip` and `detail` are returned with `err` set to the read error.
   - This is harmless, but it makes a read failure look like a failed pull.

**Traced with no defect**

- **`runHostRecordsPull` up-to-date branch:**
  - Local tip equal to upstream returns nil through the earlier branch.
  - Local tip ahead of upstream makes `IsAncestor(upstream, tip)` true, so it returns nil with nothing moved.
  - A diverged branch gives false then false, which hits the refusal.
  - A failure of either `IsAncestor` call propagates.
  - The new check comes before `refuseHeldIndex` and `moveOwnRef`, so an ahead branch runs no ref move.
- **Undo path:** the `ReadTreeMove` failure still moves the branch back under compare-and-swap, with the new wording.
- **`retryBoltPush`:**
  - A route that skips returns deferred before any lock is taken.
  - A route error returns before the push lock.
  - With no route the old fetch, write-lock and replay sequence is unchanged.
  - The relocated function keeps its signature, so `PushRecorded` still holds.
  - The `err` inside `if route == nil` is a new variable that shadows the outer `err` and `deferred`. `deferred, err = ...` assigns the inner `err` and the named `deferred`, and both are checked right there, so nothing is lost.
- **Test:** each assertion in the extended subtest was seen failing with the defect in place.
  - With the up-to-date check disabled, the ahead branch lands in the "diverged" refusal.
  - With the undo disabled, the refused pull leaves the tip moved.

**Tool calls**

- I ran one grep over `fabriccore/hubpull.go` (the `BoardPath` uses) and one over `bolt.go` (`runPull`). My context did not hold how `HubPullRule` builds the board action.
- I read `fabriccore/hubpull.go` lines 85-103 to see when the board action is listed and whether it is guarded by `SkipGit`.

I created no throwaway repositories.
