```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes.

**List: each function or branch, the case I ran, correct or not**

- **`pushOwnerCommit`, claim, attempt 2 still ahead** (`internal/boardengine/ownerset.go:430-436`).
  - Case: a claim whose first push origin rejects over a moved ref, while another process holds the board write lock through the sleep. `retryBoltPush` returns `deferred=true` (`internal/fabricengine/pushclassified.go:1052-1053`), `job.deferral()` records a deferred push and returns nil, and `HasUnpushed` reads true. The function logs, calls `SpawnSync` and returns nil.
  - Correct for the case the board entry describes: the claim commit stays local and is recorded as owed.
  - Not correct as documented: the spawned pusher does not carry the commit while the lock is still held (finding 1).
- **Same branch, deferral from an uncommitted change on a replayed path rather than a held lock** (`pushclassified.go:1026`, `:1069`).
  - Case: the board checkout has a dirty rendered file and no lock holder. The function takes the same branch, logs "a held board lock keeps the claim's push deferred", spawns a pusher that defers in turn, and returns nil.
  - The claim stands locally and nothing will push it until the dirty path is cleared. The log names the wrong cause (finding 3).
  - Reaching this needs a dirty replayed path when the claim's own commit has already committed `board.json` and the rendered files, so the window is narrow.
- **`pushOwnerCommit`, non-claim, attempt 2 still ahead** (`ownerset.go:437`).
  - Case: an owner write under a held lock. It returns the `lym board sync` refusal and does not match `ErrClaimPushRefused`. Correct.
- **`pushOwnerCommit`, claim rejected over a moved ref** (`ownerset.go:416-417`). Unchanged; it still wraps `ErrClaimPushRefused`. Correct.
- **`SetOwners` after the claim's deferred push returns nil** (`ownerset.go:206-234`).
  - Case: the claim was committed locally and the push deferred. `ReadOwners` reads the local `board.json`; the effective owner is "" or this machine, so `Recorded=[slug]` and `Lost` is nil.
  - Correct against the local board, which is what the claim's caller (`battencli/owner.go:229-244`) consumes.
- **`SpawnSync` return discarded** (`ownerset.go:434`).
  - Case: `selfexec.LymBinary` fails, or `filepath.Abs` fails. `spawnSync` returns at `spawn.go:43-50` without logging, and the caller discards the error.
  - Not correct as commented (finding 2).
- **`SpawnSync` under test** (`spawn.go:26-27`). Case: test binary with `spawnUnderTest` false. It returns nil without spawning. Correct; the test needs no pusher.

**Findings**

1. **LOW, design.** Location: `internal/boardengine/ownerset.go:398-401, 431-435`; the doc line in `internal/boardengine/doc.go:447-448` makes the same claim.
   - Summary: the pusher `pushOwnerCommit` spawns starts at once, typically while the deferring lock holder still holds the board write lock, so it does not carry the claim commit.
   - What happens: its push is rejected again, and `retryBoltPush` finds the write lock held, reports a deferral and returns nil. `coalescePush` sees no progress and exits.
   - What carries the claim: only a later push. That is either the lock holder's own push after it releases, or the run's next board write.
   - When no later push follows: a holder such as a pull-only `PullBolt` never pushes (`internal/fabricengine/bolt.go:194-205`: "It never pushes."). If that holder's run then stops, nothing pushes the claim until the next board write.
   - Evidence:
     - `internal/fabricengine/pushclassified.go:1048-1053`: a held write lock returns deferred.
     - `internal/fabricengine/coalesce.go:36-43`: the pusher exits on no progress.
     - `internal/fabricengine/coalesce.go:65-66`: a deferral leaves the commits for a later push.
   - Impact: the claim is not lost, since the push is recorded as owed and the run's next status write spawns a pusher. Only the "the pusher carries it" wording is wrong.
2. **LOW, consistency.** Location: `internal/boardengine/ownerset.go:433-434`.
   - Summary: the comment says "A failed spawn is logged by SpawnSync", but `spawnSync` returns two failures unlogged, and the caller discards the error.
   - Unlogged failures: the executable lookup (`syncExecutable()`) and `filepath.Abs`. Only a failed `cmd.Start` is logged.
   - Evidence: `internal/boardengine/spawn.go:43-50` (unlogged returns) and `spawn.go:56-58` (the only Warn).
3. **LOW, consistency.** Location: `internal/boardengine/ownerset.go:432`.
   - Summary: the new branch logs "a held board lock keeps the claim's push deferred" for every deferral. `retryBoltPush` also defers on an uncommitted change on a replayed path, with no lock held, and the pusher then defers the same way.
   - Evidence: `internal/fabricengine/pushclassified.go:1026` and `:1069`.

I created no throwaway repositories.

Tool calls:
1. Read `internal/fabricengine/coalesce.go:20-79`: my context did not show what the spawned board pusher does on a deferral.
2. Grepped `internal/fabricengine/bolt.go:194-260` for its lock and push lines: my context did not show whether `PullThenCommitWritten` holds the board write lock and whether it pushes.
