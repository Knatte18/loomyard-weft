```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the goal points of the board entry.

The answer key is a decision record alone. It has no `Added after Discussion` entries and no rulings.

**Goal points**
- G1: record the holder (pid, command, start time) when the lock is taken.
- G2: name the holder in the `stayed locked` refusal of heddleengine's `Renderer.read`.
- G3: name the holder in "other bounded lock waits".
- Context only, not a deliverable: issue #526 asks what holds the lock for 30s. The entry's own remedy is G1 to G3.

**Changes to decisions**

| Change | Traces to |
|---|---|
| C1 `oslock.go`: `Holder`, `ReadHolder`, `recordHolderAt`, `writeHolder`, `holderCommand`, the three path acquires, `Release` clearing the record | G1; clearing on release is forced by G1 |
| C2 `flock_linux.go` `LockFile` writes and clears the record | G1 |
| C3 `lock.go` `HolderNote` | G2, G3 |
| C4 `heddleengine/render.go` refusal and doc comment | G2 |
| C5 `heddlecli/verbs.go` `saveLocked` | G3 |
| C6 `boardengine/sync.go` `acquireBoardWriteLock` | G3 |
| C7 `hubevents/record.go` `appendLocking` | G3 |
| C8 `claudeengine/loginrenew.go`, `tenting/tenting.go`, `orchcli/stop.go` | G3 |
| C9 `battenshed/deps.go` `PrimeLock` comment | forced by C1, since the old "carries no holder record" became false |
| C10 `lock_test.go` rows | forced by C1 and C3 |
| C11 `PATTERN-sole-parsers.md` entry | forced by C1, a new on-disk format |

**Decisions to changes**
- G1: C1 and C2 build it for the exclusive acquires.
- G2: C4 builds it.
- G3: C5 to C8 build it in part; see F1.

No change is unrequested scope.

**Findings**

**F1. MEDIUM, class `scope`. Location: `internal/fabricengine/coalesce.go:43`, the clearest of several sites.**

Summary: G3 asks for the holder in "other bounded lock waits". The diff covers six and leaves other bounded waits that run out with a refusal naming no holder. This is one enumeration gap, not one finding per site.

The first group ends in a "still held after" style refusal, and `lock.HolderNote(lockPath)` fits as it did in the changed sites:
- `internal/fabricengine/coalesce.go:43`: `coalescePush`, "%s is still held after %s". The Bolt sync's push lock goes through it, so `PusherSync` names the holder for the board write lock but not for the push lock taken just before it.
- `internal/fabricengine/hubworkspace.go:276`: "the hub workspace lock %s is still held after %s".
- `internal/hubreconcile/walk.go:70`, message at `hubreconcile.go:87`: `LockTimeoutError`.
- `internal/fabricengine/takeoverwrite.go:299`: "the push lock of %s stayed held".
- Teardown lock refusals:
  - `internal/fabricengine/handover.go:204`
  - `internal/fabricengine/ownerarchive.go:63`
  - `internal/fabricengine/takeoverwrite.go:147`
  - `internal/fabricengine/teardownlock.go:167`
  - `internal/fabricengine/pushanchored.go:439`
- `internal/pairteardown/cancel.go:236`: the records write lock. It tells the reader to find the holder by hand with `lym tender status` or `ps`, which is the lookup this task removes.
- `internal/driftengine/capture.go:68` and `internal/driftengine/compare.go:78`.
- `internal/pairteardown/loop.go:62`: a polled `TryAcquire` loop.

The second group waits only `ProbeGrace` or reports "already running", so leaving it out is arguable: `shedengine/run.go:567` and `:626`, `sheddriver/driveverb.go`, `hubview`, `creelengine`, `dobbyengine`, `slackengine`.

`pushanchored.go:172` needs nothing, since it already names its holder through `fabric.push.holder`.

`_lym/landing/summary.md` lists what is covered and names only the batten waits as left out, so the other gaps are undisclosed.

Fix: add `lock.HolderNote` to the first group's refusals. State in the change description why any site stays without it.

**F2. MEDIUM, class `scope`. Location: `internal/battenshed/primelockwait.go:56` and `internal/battenshed/land.go:447`.**

Summary: the batten prime lock wait (10 minutes) and the bounded `acquirePolled` wait are bounded lock waits under G3, and the diff leaves both reasons without a holder. It edits only the `PrimeLock` comment (`internal/battenshed/deps.go:87`).

The change description gives two reasons, and neither is a limit in the answer key:
- "Injected acquire closure": `PrimeLock.Path` is already at hand where both reasons are built, so the closure does not block the note.
- "Their tests pin the exact text": the pins at `produceroutcomes_test.go:39` and `:195` are assertions a requested message change would update.

The land lock's own wait passes bound 0 (`land.go`, `acquireLandLock`), so it never runs out and needs no note. The summary's "prime and land lock waits" overstates that part.

Fix: append the holder note to both reasons and update the two pinned expectations. The parameter named `lock` shadows the package in both functions, so the import needs an alias or the parameter a new name.

This can be merged with F1 as one enumeration gap. I list it apart because the diff names this omission and defends it.

**Tool calls:** none. Throwaway repositories created: none.
