---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/ownerset.go#pushOwnerCommit
    summary: The comments and the change description say the spawned board pusher carries the deferred claim commit, but a pusher started while the lock holder still holds the board write lock defers again and exits; the holder's own push or the board's next push carries it.
    fix: "Reword the claim lines to say the commit stays owed for the board's next push, and the pusher started here is one attempt that defers again while the lock stays held. Edit ownerset.go lines 400-401 (pushOwnerCommit doc) to: \"A claim whose second push is still deferred is committed all the same: the push stays owed for the board's next push, and it starts the board's pusher and returns nil.\" Edit ownerset.go line 135 (SetOwners doc) to: \"A claim's push that a held lock keeps deferred stays owed for the board's next push.\" Edit internal/boardengine/doc.go lines 447-448 so the second line reads: \"the claim stands committed, its push stays owed for the board's next push, and the write starts the board's pusher.\" In _lym/landing/summary.md, the first What-changes bullet, replace \"which carries the commit\" with \"and the push stays owed until the lock holder's push or the board's next push carries it\". No code change."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/ownerset.go:433
    summary: The comment says SpawnSync logs a failed spawn, but spawnSync returns a failed executable lookup and a failed filepath.Abs unlogged, and the caller discards the error.
    fix: "In pushOwnerCommit, replace the comment line at ownerset.go:433 and `_ = SpawnSync(boardDir)` at :434 with `if err := SpawnSync(boardDir); err != nil { logger.Warn(\"boardengine: the board pusher for a deferred claim did not start, so the commit stays for the board's next push\", \"path\", boardDir, \"error\", err) }`. logger is already imported in ownerset.go and used as logger.Warn in renderOwnerWrite. Run lym loom fmt on the file."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/ownerset.go:432
    summary: The new branch's log line names a held board lock as the cause of every deferral, but retryBoltPush also defers on an uncommitted change on a replayed path with no lock held.
    fix: "Change the message at ownerset.go:432 to \"boardengine: the claim's push stays deferred after its retry, so the board pusher is started\", keeping the \"path\", boardDir pair."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/stopclass/stopclass.go:13
    summary: The ClassBoardClaim doc still says the class takes a start failing on a held board lock, which the diff made impossible; only a claim push origin refused over a moved ref reaches the class now.
    fix: "Replace the comment at internal/stopclass/stopclass.go:13 with \"// ClassBoardClaim is a board claim push origin refused over a moved ref at Worktree-Create.\""
---

### [LOW] The claim's comments say the spawned pusher carries the commit

**Location:** `internal/boardengine/ownerset.go#pushOwnerCommit`, with the same wording at `ownerset.go:135`, `internal/boardengine/doc.go:447-448` and `_lym/landing/summary.md:12`.

**Issue:** The pusher `pushOwnerCommit` starts runs at once, usually while the lock holder that deferred the claim still holds the board write lock.
Its push is rejected, `retryBoltPush` finds the write lock held and reports a deferral (`internal/fabricengine/pushclassified.go:1048-1053`), and `coalescePush` returns on no progress (`internal/fabricengine/coalesce.go:36-43`).
The claim reaches origin through a later push: the holder's own push or the board's next write.
A holder that never pushes, such as a pull-only write (`internal/fabricengine/bolt.go:205`, "It never pushes."), leaves it to the run's next board write.
The deferral is recorded as owed (`pushclassified.go:574-583`), so nothing is lost; only the wording is wrong.

### [LOW] The comment says SpawnSync logs every failed spawn

**Location:** `internal/boardengine/ownerset.go:433`

**Issue:** `spawnSync` returns a failed `syncExecutable()` and a failed `filepath.Abs` without a log line (`internal/boardengine/spawn.go:43-50`); only a failed `cmd.Start` is logged (`spawn.go:56-58`).
The caller discards the error, so those two failures leave no trace.

### [LOW] The log line names a held lock for every deferral

**Location:** `internal/boardengine/ownerset.go:432`

**Issue:** `retryBoltPush` also reports a deferral for an uncommitted change on a replayed path with no lock held (`internal/fabricengine/pushclassified.go:1026`, `:1069`).
That deferral takes the same branch.
Since the claim's own commit has already committed `board.json` and the rendered files, the case is narrow, but the log line then names the wrong cause.

### [LOW] stopclass still says a held board lock yields a board-claim stop

**Location:** `internal/stopclass/stopclass.go:13`

**Issue:** The `ClassBoardClaim` doc says "a start failing on a held board lock among them".
After this diff, a claim whose push a held lock defers returns nil (`ownerset.go:430-436`), so it reaches neither `ErrClaimPushRefused` nor `TransientBoardClaim`.
The diff updated the sibling doc at `internal/shedengine/transient.go:29` and left this one.

## Rejected

- No fork finding was rejected.
  I also considered the `two-way` merge-danger call and kept it.
  The diff changes no record format and no setting.
  The background pusher it starts pushes a commit the base code had already committed and recorded as owed for the next push, so reverting the change pushes or deletes nothing new.

## Focus resolution

- Which states reach the new success path: a held board write lock during the retry, and an uncommitted change on a replayed path.
  Both leave the claim committed locally with a deferred push recorded as owed.
  Reporting the claim as standing is sound, since `claimBoardEntry` (`internal/battencli/owner.go:229-244`) reads only the local result.
  The log line's cause is F3.
- The pusher and the carry claim: see F1. A failed spawn still leaves the owed push for the next board push; its logging is F2.
- SetOwners after a deferred push: `ReadOwners` reads the local `board.json`, so `Recorded` and `Lost` describe the local claim.
  The only claim caller relies on nothing being on origin.
  The change description's design claims hold: the owner check runs in `writeOwners` after the pull, and a competing write on origin wins the replay.
- Stale text: `internal/stopclass/stopclass.go:13` (F4). The other `board-claim` mentions name no cause.
  The changed doc comments match what the code returns, apart from F1.
- The test rows: the claim row's base assertion, a match of `ErrClaimPushRefused`, is replaced by the behaviour the goal asks for.
  The new assertions pin a nil error, `Recorded`, and the local and origin board content.
  The non-claim row keeps its refusal and its negative match, so no check is loosened.
  `SpawnSync` returns nil without spawning in a test binary (`spawn.go:26-28`), so the row cannot catch a dropped spawn.
  The spawn guards nothing critical, since the push is already owed, so this raises no finding.
