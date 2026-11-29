---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: handler
    location: internal/fabricengine/merge.go#readSync
    summary: A merge into its target still fetches the code side while it holds the weft write lock, so a records commit such as decision add's still queues behind a fetch, and the new package-doc rule that the weft write lock covers local work alone is false.
    fix: "Move the best-effort fetch out of the locked phase. In internal/fabriccore/mergeflow.go add an early field (for example FieldMergeFetch) that the flow asks with before(...) when intoTarget is set, ahead of the locked reads; in internal/fabricengine/merge.go read it in readField by running the existing upstreamSHAAt check and f.code.Fetch() with its Warn on failure, and strip the fetch from readSync so FieldMergeSync, still asked with locked(...), only classes the checkout against the upstream already fetched. Update the merge-flow doc lines in internal/fabricengine/doc.go (around lines 546-552, which say the sync step re-decides after its own fetches under the combined write lock) to say the fetch runs before the lock. fabriccore stays I/O-free, since it only names the field."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/fabricengine/bolt.go#pullLocked
    summary: The board and weft lock order flips from write-then-push to push-then-write with both waits unbounded, so while a process built at the review base runs beside one built from this tree, the old pull or retry holding the write lock and the new pull holding the push lock deadlock each other, and the change description's two-way door and fabric blast radius do not name it.
    fix: "Choose one. (a) Make the new side unable to deadlock against either order: in pullLocked and in lockWeftForReplay (internal/fabricengine/pull.go), take the write lock after the push lock by lock.TryAcquireWriteLock, and when it is held release the push lock, wait, and start again, with the wait backing off and waking at most once a second as PATTERN-daemon-wakeups requires; retryBoltPush already try-acquires. (b) Accept the window: state in _lym/landing/summary.md's Merge danger section that every running lym process on a hub must be restarted together, and set the Blast radius line to the one word hub, since a deadlock stalls every board and records writer there."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/loomcli/decision.go#copyRecordToBoard
    summary: The entry's goal point that decision add returns in about a second once the record is committed and agents are told is neither built nor shown; the diff never touches the verb, and notifyLiveRuns' creel-start backoff from 1 s stays on its path.
    fix: "Show the verb returns in about a second with another process holding the board and weft push locks, by a timed run whose figures go in _lym/landing/summary.md; if the creel-start backoff in notifyLiveRuns keeps it over, bound that backoff on this path. If the fixer judges the backoff out of reach, leave the code and defer to the run's parent for a ruling."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md
    summary: The entry asks for each step of decision add to be measured under load before and after; the range carries no figure, and the stated reason that the load cannot be reproduced does not hold for the cause the entry names, a queue behind held push locks.
    fix: "Time each step of lym loom decision add (board copy, records commit, notify) at the review base and on this tree, with another process holding lym-push.lock on the board and fabric.push.lock on the weft, and put the before and after figures per step in the change description, replacing the No timings were taken bullet."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/pull_integration_test.go#TestPull_ReplayHeldByAPauseWithoutTheWeftLocks
    summary: The weft replay's new order, push lock before weft write lock, has no test that fails on the old order; the pause-gate test passes under either order.
    fix: "Add a row beside TestPull_ReplayHeldByAPauseWithoutTheWeftLocks that holds fabric.push.lock in the weft lock directory, runs Fabric.Pull on a diverged weft in a goroutine, waits by polling with a deadline until the weft tracking ref reaches the moved upstream (the weft pull fetches before lockWeftForReplay), then asserts with LockFreeForTest that weft.write.lock is free, releases the push lock and asserts the replay landed. Follow the shape of the new board row in boltpullfirst_integration_test.go. Unverified: that the weft fetch on this path moves the tracking ref before the push-lock wait in every fixture shape; confirm in settleUnmovedWeft's caller."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/pushclassified.go#retryBoltPush
    summary: Neither retryBoltPush nor retryWeftPush has a test that fails if the write lock is held across PushRebaseFree, the change the entry asks for.
    fix: "Add one row per retry to the existing push-retry tests (boltpullfirst_integration_test.go for the board, pushclasses_integration_test.go for the weft): arrange a rejected first push, install on the fixture's bare origin a pre-receive hook that blocks until a marker file appears, assert with LockFreeForTest that board.lock (or weft.write.lock) is free while the second push waits in the hook, then write the marker and assert the push lands. Unverified: that the hermetic git setup runs hooks in the bare origin (core.hooksPath may be overridden); if it does not, say so and raise the gap with the parent instead."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/fabricengine/pushclassified.go#retryBoltPush
    summary: retryBoltPush now fetches before it tries the board write lock, so with origin unreachable and the write lock held it returns a fetch error rather than the deferral its doc and PushRecorded's doc promise for a held write lock.
    fix: "In retryBoltPush's doc comment and in PushRecorded's doc in internal/fabricengine/bolt.go, state that a failed fetch is returned before the write lock is tried, so a held write lock defers only once the fetch succeeded."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/fabricengine/boltpullfirst_integration_test.go#TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks
    summary: retryBoltPush's new order, fetch with no lock held and the write-lock try after the push lock, has no row that fails on the old order.
    fix: "Add a row that holds the board's lym-push.lock, triggers a rejected PushRecorded in a goroutine, waits by polling with a deadline until the board tracking ref reaches the moved upstream, asserts with LockFreeForTest that board.lock is free, then releases the push lock and asserts the push landed."
---

### [BLOCKING] Merge into target fetches under the weft write lock

**Location:** `internal/fabricengine/merge.go#readSync`

**Issue:** The entry says never to hold `board.lock` or the weft write lock across a fetch.
`mergeRun.lock` takes the weft write lock for `PhaseUnderLock` (`merge.go:161-173`).
`internal/fabriccore/mergeflow.go:245-246` asks `FieldMergeSync` with `locked(...)` when the merge goes into its target, and `readSync` runs `f.code.Fetch()` (`merge.go:371`).
So a records commit, such as `decision add`'s, still waits on a network fetch through the weft write lock.
The diff's new package-doc paragraph (`doc.go:169-172`) says the weft write lock covers local work alone, which this holder contradicts.
The affected-set lens reported the same doc contradiction.

### [MEDIUM] Opposite lock orders between old and new binaries can deadlock

**Location:** `internal/fabricengine/bolt.go#pullLocked`

**Issue:** At the review base, `Bolt.Pull`/`PullThenCommitWritten` held `board.lock` and blocked on `lym-push.lock`, and `retryBoltPush` held `board.lock` and blocked on it too.
`lockWeftForReplay` held `weft.write.lock` and blocked on `fabric.push.lock`.
This tree holds the push lock and blocks on the write lock (`lock.AcquireWriteLock`, unbounded) in `pullLocked` and `lockWeftForReplay`.
A long-lived process built at the base, such as a background pusher or a dobby, that runs beside a new one can hold one lock each and wait forever.
Within this tree alone no blocking holder is left in the old order: every other blocking `board.lock` and weft-write holder does local work, and `tryRecordsLocks` only try-acquires.
The change description calls the door `two-way` with blast radius `fabric` and does not name this window.

### [MEDIUM] decision add's one-second return is neither built nor shown

**Location:** `internal/loomcli/decision.go#copyRecordToBoard`

**Issue:** The goal says `decision add` returns once the record is committed locally and the live agents are told, in about a second.
The diff never touches the verb, and the change description makes no timing claim.
The entry names `notifyLiveRuns`' backoff from 1 s when the creel daemon must start, and it still runs after `copyRecordToBoard` (`decision.go:1212-1218`).

### [MEDIUM] No before-and-after measurement of the verb's steps

**Location:** `_lym/landing/summary.md`

**Issue:** The goal asks to measure each step of the verb under load before and after.
The range holds no figure.
The description's reason, that the load cannot be reproduced on demand, does not cover the cause the entry names:
a queue behind held push locks can be staged at will, as the new board test row does for a pull.

### [MEDIUM] Weft lock order has no failing-on-old test

**Location:** `internal/fabricengine/pull_integration_test.go#TestPull_ReplayHeldByAPauseWithoutTheWeftLocks`

**Issue:** That test asserts both weft locks are free while the pause holds the pull, which is true under either order, so it passes at the review base.
No other test reaches `lockWeftForReplay`'s order.

### [MEDIUM] Retries releasing the write lock before the push are untested

**Location:** `internal/fabricengine/pushclassified.go#retryBoltPush`

**Issue:** `retryBoltPush` and `retryWeftPush` now release their write lock before `PushRebaseFree`.
`TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks` checks the locks only at pause waits, and the weft deferral row in `pushclasses_integration_test.go` pins the held-lock deferral.
Neither would fail if the write lock were held across the second push.

### [LOW] A fetch failure now pre-empts the held-write-lock deferral

**Location:** `internal/fabricengine/pushclassified.go#retryBoltPush`

**Issue:** At the base, a held `board.lock` deferred at once with no network call.
Now the fetch runs first, so with origin unreachable the retry returns the fetch error, which `PushRecorded` records as a failed push, while its doc and `retryBoltPush`'s still promise a deferral for a held write lock.

### [LOW] retryBoltPush's fetch-first order has no failing-on-old test

**Location:** `internal/fabricengine/boltpullfirst_integration_test.go#TestBolt_PushRecordedRetryHeldByAPauseWithoutTheBoardLocks`

**Issue:** No row shows the retry fetching with no lock held or trying the write lock only after the push lock; every existing retry row passes under the base's order.

## Rejected

- Affected-set F1 (doc.go contradiction): the same defect as F1, which fixes the doc together with the merge fetch.
- Stale or since-moved upstream after the lock-free fetch: the correctness lens ran the case; `pullFetched` and `replayBoltOntoUpstream` read the upstream under the locks, a stale weft upstream replays nothing, and concurrent fetches serialize on gitrepo's remote-refs lock, so nothing differs wrongly.
- Change description claims about `tryRecordsLocks`, the `HoldPairPushLock` caller and the pause-gate tests: each holds against the code (`originreconcilemoves.go` try-only, `landingdeps.go:608-614` push then write, the pause rows assert both locks free).
