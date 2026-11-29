```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff changes, I ran one concrete case through the code, including the error paths.

**Per function or branch: the case I ran, and whether it is correct**

- **`fetchForPull`**
  - Origin layout unreadable: returns err, nothing fetched. Same as the old `pullFirst` guard. Correct.
  - Fetch fails: returns `(fetchErr, nil)`. Correct.
- **`pullLocked`**
  - `PushLockPath` fails: returns nil lock and the error. Correct.
  - Push lock acquire fails: returns the wrapped error. Correct.
  - Write lock acquire fails: the deferred release frees the push lock and no lock is returned. Correct.
  - `pullFetched` errors: write lock released, nil returned, deferred release frees the push lock. Correct.
  - `pullFetched` skips: write lock handed to the caller and push lock released. Correct.
- **`pullFetched`**
  - `fetchErr` set and no upstream: returns `("", "", nil)`. Correct.
  - `fetchErr` set and an upstream exists: skips as `fetch_failed` with the fetch's own error in the detail. The old code put `err` there and the diff fixes it to `fetchErr`. Correct.
  - No `fetchErr`: the upstream is read under both locks, so a tracking ref that another local pusher moved during the push-lock wait is seen. Correct.
- **`Bolt.Pull`**
  - `SkipGit`: returns before the gate. Correct.
  - Fetch-layout error: returns it. Correct.
  - Skip: releases the write lock and returns skip and detail. Correct.
  - Error: no lock is held. Correct.
- **`PullThenCommitWritten`**
  - `fetchForPull` error: returns err. The Mutations snapshot now lands on this early return too, because the defer is registered first. Harmless. Correct.
  - Skip: the deferred release frees the lock and the result carries Skipped. Correct.
  - Writes run under the write lock alone, with the push lock free. Same as the old code, where `pullFirst` released the push lock on return. Correct.
- **`lockWeftForReplay`**
  - Push acquire fails: gate left, error returned. Correct.
  - Write acquire fails: the push holder is released, gate left, error returned. Correct.
  - Release: write lock, then push lock, then gate. Correct.
- **Weft pull with a stale upstream** (`settleUnmovedWeft` reads upstream and `ahead` before `lockWeftForReplay`)
  - Case: during the now longer push-lock wait, a coalesced push's `retryWeftPush` replays the weft onto a newer upstream U2.
  - Once the pull holds both locks, `replayWeft` gets the stale U1. `replayAhead` finds U1 already under HEAD, so behind is 0 and nothing is replayed (`replay.go:412-423`).
  - The stale `ended` set is unused in that case. Correct.
- **`retryWeftPush` / `replayWeftOntoUpstream`**
  - No upstream: the replay returns `(false, nil)`, then the branch pushes. Same as before. Correct.
  - Write lock held: deferral. Correct.
  - Dirty replay: returns true and releases the write lock. Correct.
  - Move or anchor stop, or a replay error: released, then returned. Correct.
  - Replay succeeds: write lock released, then `PushRebaseFree` runs under the caller's push lock. The ordinary records push step also runs with no write lock held (`coalesce.go:211-215`), so a commit landing in that window is nothing new. Correct.
  - Every early return and deferral of the inlined code is kept, including `handedOver` with a nil `ended`. Correct.
- **`retryBoltPush` / `replayBoltOntoUpstream`**
  - Fetch fails: error returned with no lock held. Correct, apart from the ordering change in the finding below.
  - Push lock fails: error returned. Correct.
  - Write lock held: deferral, and the deferred release frees the push lock. Correct.
  - Replay deferred or errors: write lock released, then returned. Correct.
  - Replay succeeds: write lock released, then `PushRebaseFree` runs under the push lock. Correct.
  - `board.push.lock`, which `Bolt.Sync` holds, is a different file from the `lym-push.lock` that `retryBoltPush` takes, so the retry does not re-take a lock its caller already holds (`internal/fabriclayout/hubpaths.go:20`). Correct.

**Findings**

1. LOW, design, `internal/fabricengine/pushclassified.go:1135-1153` (`retryBoltPush`).
   - Summary: when origin is unreachable and another writer holds the board write lock, the retry now fails on the fetch instead of deferring.
   - Before: the try-acquire came first, so a held write lock deferred at once and returned `(true, nil)` without touching the network.
   - Now: the fetch runs first, so the same case returns the fetch error. `PushRecorded` treats that as a failed push instead of a deferral.
   - The function's doc still says "A held write lock … report[s] a deferral", but a fetch failure now pre-empts that.
   - Evidence: diff hunk at `pushclassified.go` lines 1132-1153 (the fetch now comes before the push lock and the `TryAcquireWriteLock`), and the `PushRecorded` doc at `bolt.go:139-141`.

No other correctness findings. One item outside my lens: the old and new binaries take the board and weft locks in opposite orders, so while both run on one hub they can deadlock. The affected-set lens or the handler owns that.

**Tool calls**
- Searched `BoardPushLockFile` and `BoltLockPath`, `pull.go:320-355` and `replayWeft`. My context lacked the board push-lock file name and the weft replay's inputs.
- Read `coalesce.go:185-225` and `replayAhead`. My context lacked the ordinary weft push step's locking and how the replay treats a stale upstream.
