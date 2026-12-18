---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/ownerplan.go:267
    summary: "The goal says the catch-up and the write refuse only when the pending push fails, but a non-claim write still refuses with ErrPushDeferred once ownerPushAttempts run out, after no push failed; no record entry or ruling licenses the bound."
    fix: "Leave the code in place and defer this finding to the run's parent, who chooses one of two: accept the bounded refusal at ownerPushAttempts (internal/boardengine/ownerset.go:32) as it stands, recorded by a ruling, or build a refusal-only-on-failure wait, which makes the wait in pushOwnerCommit (internal/boardengine/ownerset.go:283) unbounded and so needs the PATTERN-daemon-wakeups rule of at most one wake a second backing off while idle."
  - id: F2
    severity: LOW
    class: design
    origin: handler
    location: internal/boardengine/ownerset_integration_test.go:350
    summary: "No test reaches pushOwnerAttempt's branch that reads a board sync whose locks stay held (ErrPushLockBusy) as still ahead; if it returned the error, the write would fail as kept locally instead of ErrPushDeferred, and the dobby would read a refused catch-up."
    fix: "Add a row to the deferrals table in TestSetOwners at internal/boardengine/ownerset_integration_test.go:350, {name: \"OwnerSyncWhoseLockStaysHeldIsRetried\", releaseOnWait: 3, wantWaits: 3}: attempt 3's sync then finds the board write lock still held, commitDirty gives up after its one-second wait with ErrPushLockBusy, and attempt 4's sync lands. The row costs one real second of lock wait, since the lock wait is ownerPushRetryWait and is not injectable. Unverified: that the row fails once the ErrPushLockBusy branch at internal/boardengine/ownerset.go:320 is removed; by the trace it should, since SetOwners would then return the wrapped busy error."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-correctness
    location: internal/boardengine/ownerset.go:32
    summary: "A non-claim write now blocks up to about 55 s (19 one-second sleeps plus up to 2 s of lock waits in each of 18 syncs) before it refuses, and writeThroughDeferredPush (internal/loomcli/aheadwiring.go:164) repeats it up to aheadOfPushAttempts times 10 s apart, about 4 minutes with no cancel."
    fix: "Defer to the run's parent, who chooses one of two: accept the stacked wait as it stands, or have the ahead_of write at internal/loomcli/aheadwiring.go:153 call board.SetAheadOf once, without writeThroughDeferredPush, now that pushOwnerCommit waits out a held lock itself."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/ownerset.go:27
    summary: "The ownerPushRetryWait doc still says it is the wait before the write pushes again after a held lock deferred the first push; it is now the wait before every later attempt and the lock wait each board sync attempt takes."
    fix: "Replace the doc at internal/boardengine/ownerset.go:27 with: `// ownerPushRetryWait is how long a board write waits between pushes while a held lock defers them, and how long each board sync attempt waits for a lock.`"
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/geometry.go:24
    summary: "The PassExitBoardPushDeferred doc still says a held board lock deferred the write's push past its retry, the single retry the diff removed; the exit now follows ownerPushAttempts attempts."
    fix: "In internal/dobbyengine/geometry.go:24, replace `and a held board lock deferred that write's push past its retry.` with `and a held board lock deferred that write's push past every retry.`"
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The change description lists the writes that gain the fix as the owner write, a run's status write and the machine registration, but the ahead_of write (Board.SetAheadOf, internal/boardengine/board.go:449) goes through the same writePushed to pushOwnerCommit path and gains it too."
    fix: "In _lym/landing/summary.md, first paragraph, change `These writes are the owner write, a run's status write and the machine registration a catch-up makes.` to `These writes are the owner write, a run's status write, the ahead_of write and the machine registration a catch-up makes.`"
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The blast radius names boardengine, but a wrong change breaks every pushed board write the package serves to other modules: the dobby's start and catch-up, a landing's done mark and the ahead_of write."
    fix: "In the change description's ## Merge danger section of _lym/landing/summary.md, change `**Blast radius:** boardengine` to `**Blast radius:** board`."
---

### [MEDIUM] The bounded refusal departs from the goal's refuse-only-on-failure

**Location:** `internal/boardengine/ownerplan.go:267`
**Issue:** The board entry's Idea says the catch-up and the write push the pending board commit themselves and refuse only when that push fails. The diff still refuses with `ErrPushDeferred` after `ownerPushAttempts` pushes, and none of them failed: `pushOwnerAttempt` turns a held lock into nil. The bound is a reasonable guard. A wait with no bound would fall under `PATTERN-daemon-wakeups`. But no `Added after Discussion` entry or ruling records the choice, so the parent decides.

### [LOW] The held-lock branch of the sync attempt is untested

**Location:** `internal/boardengine/ownerset_integration_test.go:350`
**Issue:** The new integration row releases the lock before the first sync attempt, so no test runs a sync whose lock stays held. That branch keeps the eventual refusal as `ErrPushDeferred`, and `battencli/drive.go:154` maps that error to `PassExitBoardPushDeferred`. If the branch broke, the dobby would read a refused start instead.

### [LOW] Worst-case wait of a deferred write and its stacking

**Location:** `internal/boardengine/ownerset.go:32`
**Issue:** The bound holds. It does turn a one-second wait into close to a minute, and the ahead_of write's own loop multiplies that to minutes, with no cancel.

### [LOW] Stale doc of ownerPushRetryWait

**Location:** `internal/boardengine/ownerset.go:27`
**Issue:** The doc describes the wait as a single retry after the first deferral. The diff also uses it between every later attempt and as the lock wait of `syncBoard`.

### [LOW] Stale doc of PassExitBoardPushDeferred

**Location:** `internal/dobbyengine/geometry.go:24`
**Issue:** "past its retry" names the single retry the diff replaced with a bounded series.

### [LOW] The change description leaves out the ahead_of write

**Location:** `_lym/landing/summary.md`
**Issue:** `SetAheadOf` shares `writePushed` and so gains the new behaviour. The description's list of writes leaves it out.

### [LOW] Blast radius narrower than what the change can break

**Location:** `_lym/landing/summary.md`
**Issue:** The changed loop serves pushed board writes that callers in `battencli`, `hubgeom`, `loomcli`, `runpusher` and `orchcli` depend on, so a fault shows across board writes and not in `boardengine` alone.

## Rejected

- The two-way door: a revert of the commit restores the single-retry behaviour. The board commits the sync path pushes are ones the board pusher would push anyway, so no new record format or outward artifact appears.
- The first commit's `Loosened-Check` naming a nonexistent test: the second commit of the range carries a correct trailer for `TestBoardWrite_PullAndPushOutcomes/APushThatReturned`. The loosened row still asserts the refusal, now at `ownerPushAttempts`.
- Lock re-entry or deadlock: every caller of `pushOwnerCommit` runs it after `PullThenCommitWritten` released the write lock, outside any `Sync` step.
- Goal point on the write that held the lock: a write under the board lock already starts the board pusher (`board.go:369`), so it needs no change, as the change description says.
