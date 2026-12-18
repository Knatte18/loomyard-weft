```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Per-function list**

- **`afterOwnerPush`** (`internal/boardengine/ownerplan.go:259-272`):
  - attempt 1, not ahead: ends with nil. Correct.
  - attempt 1, ahead: retries. Correct.
  - attempt 2, ahead, claim: starts the pusher. Correct.
  - attempt 2, ahead, no claim: retries (new branch). Correct.
  - attempt 19, ahead: retries. Correct.
  - attempt 20 (`ownerPushAttempts`), ahead: returns an error wrapping `ErrPushDeferred`. Correct.
  - That makes 20 pushes and 19 waits in all, which matches "up to ownerPushAttempts pushes in all".
- **`pushOwnerAttempt`, attempts 1 and 2** (`ownerset.go:315-318`): unchanged `PushRecorded` path. Correct.
- **`pushOwnerAttempt`, attempt 3, board write lock still held by another writer:**
  - `syncBoard` → `coalescePush` takes the board push lock, then `commitDirty` waits 1s for the write lock (`sync.go:131-147`, `166`).
  - That returns `ErrPushLockBusy` before anything is committed or pushed. It is swallowed to nil, `HasUnpushed` then reads true, and the write retries.
  - Correct. No commit or push is lost, because the busy error only comes before the commit.
- **`pushOwnerAttempt`, attempt 3, board push lock held** (by `lym board sync` or the background pusher): `coalescePush` waits 1s and returns `ErrPushLockBusy` with the step never run (`coalesce.go:37-38`). The write treats it as still ahead. Correct.
- **`pushOwnerAttempt`, attempt 3, locks free, origin moved:**
  - `commitDirty` commits nothing, then `bolt.Push` runs `retryBoltPush`: fetch, replay under the write lock, push (`boltpushretry.go:41-71`).
  - It lands, `HasUnpushed` reads false, `SettleOwedPush` runs and the write ends with nil.
  - This is the path the integration row `OwnerPushHeldPastItsRetryLandsThroughABoardSync` covers: waits 1 and 2, release on wait 2, then a sync. Correct.
- **`pushOwnerAttempt`, attempt 3, write lock taken between `commitDirty`'s release and `retryBoltPush`'s `TryAcquire`:**
  - `deferral()` with `OwedUnrecorded` unset returns nil (`pushclassified.go:562-571`), so the step returns `committed||losses` and the loop ends with nil.
  - The board still reads ahead, so the write retries. Correct.
- **`pushOwnerAttempt`, attempt 3, transport failure:**
  - `bolt.Push` returns a `*PushFailedError`, which `syncBoard` wraps as "sync push: %w" (`sync.go:117-118`).
  - `ownerPushError`'s `errors.As` still finds it, so the result is `ErrOwnerOriginUnreachable` (`ownerplan.go:237-241`). Correct.
  - `ErrClaimPushRefused` cannot arise here, since a claim never reaches attempt 3. Correct.
- **`pushOwnerAttempt`, another writer left an uncommitted board file:**
  - `commitDirty` commits it as "board sync" under the write lock, then pushes it. The write ends level. Correct.
  - Inside a tent, `Bolt.Commit` sends it to the host as a board commit (`bolt.go:41-55`). Correct.
- **Replay losses and mutations on the sync path:**
  - `syncBoard`'s step appends its own losses (`sync.go:116`), and the caller's `rec` stays empty, so it appends nothing.
  - Dropped seed commits are logged by `Bolt.Push` (`bolt.go:160-164`) and not recorded in `rec`. No caller of `pushOwnerCommit` reads `rec` beyond its replay losses. Correct.
- **Failed-push records and notices on the sync path:** each deferral or failure goes through `recordPushFailure`, which merges into one record per branch and sends a notice only when `MergeFailedPush` says one is due (`failedpush.go:70-85`). So 18 more attempts add no flood of notices. Correct.
- **Skip flags:** `pushOwnerCommit` runs only with skip-git and skip-push both off (`ownerset.go:183-204`, `board.go:487-504`, `registrysetter.go:171-187`), so passing them to `syncBoard` is inert. Correct.
- **Lock re-entry:** each of the three callers calls `pushOwnerCommit` after `PullThenCommitWritten` has returned and released the write lock, and none runs inside a `Sync` step. So no caller already holds either lock. Correct.
- **Integration rows `RetriedPushLands` (1 wait) and `ClaimPushStillAheadIsKeptForTheBoardPusher` (1 wait):** traced; correct.

**Findings**

1. **LOW · design · `internal/boardengine/ownerset.go:319` (`pushOwnerAttempt`):** a non-claim board write now blocks for up to about 55s before it refuses, and stacked retries make that minutes.
   - Each sync attempt waits up to `ownerPushRetryWait` (1s) for the push lock (`coalesce.go:33-38`) and again for the write lock (`sync.go:161-166`), and the write sleeps 1s between attempts.
   - Worst case: 19 sleeps × 1s plus 18 syncs × 2s of lock waits, network time not counted.
   - `writeThroughDeferredPush` makes up to `aheadOfPushAttempts` writes 10s apart (`internal/loomcli/aheadwiring.go:164-171`; its test pins 4 writes at `aheadwiring_test.go:59`). That gives roughly 4 × 55s + 30s, about 4 minutes.
   - Its doc says "No cancel ends the waits" (`aheadwiring.go:163`), so every wait in the chain runs to its end.
   - The bound holds and nothing is wrong. It is only a much longer synchronous block for verbs and passes that wait on these writes. Neither the summary nor the doc comments state the figure.

No other function or branch the diff changes gave a wrong result, a swallowed or misreported error, or inconsistent state on a failure path.

Tool calls:
1. Read `fabricengine/bolt.go` 30–66 (`Bolt.Commit`, for the tent route of the sync's commit), `recordPushFailure` and `IsOwedClass` (for how deferral records and notices build up over the added attempts). My context had neither.

Throwaway repositories created: none.
