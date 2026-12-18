---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/scheduler.go#leaseSlots
    summary: a pool of 0 (no approved peer, or a missing or unreadable policy read by any connection) clips a queued request to 0 slots, which grantHeads grants with no slot, so a run can proceed outside the pool
    fix: "In leaseSlots in lymnet/farmserve/scheduler.go, return max(slots, 1) instead of slots, so a request always asks for at least one slot and waits on an empty pool instead of being granted with none; resize already recomputes every queued count from its request when the pool grows again. Add one row to TestScheduler in lymnet/farmserve/scheduler_test.go beside ARaisedPoolGrantsTheRequestThatWaited: schedulerOf(1, 8000, nil), log.ask(s, 1, 1, 0) granted, log.ask(s, 2, 1, 0) queued, s.resize(0, peerShare{}), s.release(\"hub\", 1), then checkGrants(t, log, 1) (run 2 not granted), then s.resize(1, peerShare{}) and checkGrants(t, log, 1, 2). Unverified: that the new row fails on the current code, which by grantHeads' check 0 > free 0 grants run 2 with zero slots."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/scheduler.go#report
    summary: once a resize shrinks the pool below the slots other peers hold, report(peer) returns a negative Slots, which the hub's chooser reads as one free slot (it tests only Slots == 0 and newSlotQueue counts below 1 as 1)
    fix: "In report in lymnet/farmserve/scheduler.go, clamp the peer's count before building the result: slots = max(slots, 0). queueReport in peers.go then takes min(0, cap) = 0, which internal/gateslot/chooser.go farmHasFreeSlots and farmWait already read as no free slot."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farm.go:736
    summary: "lym gate status reports each farm's slots from farmlisten.Farm.Slots, set once from the Hello, so the figure goes stale once an approval resizes the pool live"
    fix: "In farmStatusOf in internal/gatecli/farm.go, report the pool from the farm's last queue report: walk record.Farms with record.Queue and each record.Others link's Farms with that link's Queue, in place of record.HeldFarms(), and set \"slots\" to queue.Pool when the queue is non-nil and its Pool is above 0, else to farm.Slots (a farm of an earlier build reports no Pool)."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:69
    summary: the change description says scheduler_test.go has three new cases, but the diff adds four; ARaisedCapGrantsThePeersRequestThatWaitedUnderTheOldCap is not listed
    fix: "In the Tests section of _lym/landing/summary.md, replace \"`scheduler_test.go` has three new cases:\" with \"`scheduler_test.go` has new cases:\" and add a bullet after the first one: \"a raised cap grants the peer's request that waited under the old cap;\"."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:90
    summary: "the Merge danger blast radius names only farm, but the diff also changes the config reconcile every module goes through (yamlengine MoveKeys and MoveBetween, configsync moveAcrossModules, configreg's run-settings mover) and drops a key from hub config files"
    fix: "In _lym/landing/summary.md, change the line \"**Blast radius:** farm\" to \"**Blast radius:** hub\"."
---

The diff makes the change D14 and the parent's 2026-12-18 entry ask for.
The farm server sizes its pool from the policy's approved caps and resizes it at every admission and Hello.
Its queue report carries the pool.
The handoff carries no count, and no server drains for more slots.
`gate.farm.slots` leaves the hub base, worktree, local and run-settings layers through an explicit Drop entry, and machine files retire it with a warning naming the unset.
`lym peer approve` prints the sum of the caps beside the default count for the threads, with a note when the sum passes them.
Every change traces to the record, and no stale statement of the old slot model is left in code, help or docs.
What remains are edge cases the new live resize opens in the scheduler, and small inaccuracies in the change description.

### [MEDIUM] A pool of 0 grants a queued request with no slot

**Location:** `lymnet/farmserve/scheduler.go#leaseSlots`

**Issue:** `readPolicy` returns the zero Policy when the file is missing or unreadable, and `admit` resizes the pool to that policy's `Pool()` on every connection's recheck.
A pool of 0 makes `leaseSlots` return `min(0, cap) = 0`, and `resize` stores that count on every queued request and calls `grant`.
`grantHeads` grants because `0 > free 0` is false, and `withinCapLocked` passes too because `peerSlots + 0 <= cap`.
The request is granted with zero slots and no slot numbers.
`answerLease` re-admits, and if the policy reads as approved by then, only `peerSlots > share.slots` is checked, so the run goes ahead holding no slot.
Before this diff the pool was at least 1 and could not change, so this could not happen.

### [LOW] A peer's reported slots can go negative after the pool shrinks

**Location:** `lymnet/farmserve/scheduler.go#report`

**Issue:** `report(peer)` computes the pool less the slots other peers hold.
A pool that shrinks below those holdings, which the new `resize` allows, gives a negative count.
`queueReport` keeps it, through `min(report.Slots, share.slots)`.
`internal/gateslot/chooser.go:300` and `:355` treat only `Slots == 0` as no free slot, and `newSlotQueue` turns any count below 1 into one free slot.
So the hub places runs on a farm that has no free slot.

### [LOW] `lym gate status` shows the pool as it was at connect

**Location:** `internal/gatecli/farm.go:736`

**Issue:** `farmStatusOf` prints `farm.Slots`, which `lymnet/farmlisten/accept.go:325` copies from the Hello once.
The pool now resizes with approvals while the farm stays connected, so the status shows a stale count.
The queue report's new `Pool` carries the current one.

### [LOW] The change description undercounts the scheduler test cases

**Location:** `_lym/landing/summary.md:69`

**Issue:** The Tests section says `scheduler_test.go` has three new cases and lists three.
The diff adds a fourth, `ARaisedCapGrantsThePeersRequestThatWaitedUnderTheOldCap`, which tests the commit that hands a peer's queued requests its raised cap.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md:90`

**Issue:** The blast radius is `farm`.
The diff also adds a new outcome to `yamlengine.MoveKeys` and `MoveBetween`, and changes `configsync`'s cross-module move and `configreg`'s settings mover.
Every module's reconcile and every run's settings go through that code.
The diff also drops a key from hub config files.
A wrong change there breaks the hub's config, not only its farm.

## Rejected

- code-affected-set F2, the edit to the `Rule:` line in `pattern/PATTERN-config-layers.md`: the parent's 2026-12-18 entry asks for a Drop entry applied on every reconcile.
  It also calls that "still a move table entry, not a silent drop, as the Constraints line asks".
  The background's Rule line lists the cases in which a reconcile removes a key, so naming the drop entry there describes the design the entry chose.
  The `PATTERN.md` index entry is unchanged, and so is the Machine layer clause the entry protects.
- Concurrent admits applying policy reads out of order: a connection whose read predates a policy write can resize the pool back to the older sum.
  The next admission, lease or recheck on any connection reads the policy again and corrects it, and `sameAdmission` then reports the new pool.
  So D14's "read at every lease" holds; the stale window is not a defect of the change.
