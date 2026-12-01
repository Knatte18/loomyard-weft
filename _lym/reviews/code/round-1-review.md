---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gateslot/chooser_test.go:412
    summary: The row OnlyTheLatestTwentyRunsCount passes with the latest-20 cap removed or reversed, so nothing pins that only the latest 20 runs count.
    fix: "In TestChooseMachine's row OnlyTheLatestTwentyRunsCount, change runs(local, \"card\", 5, 1000) to runs(local, \"card\", 21, 1000), keeping runs(local, \"card\", 20, 10) after it and the row's want values (MachineLocal, wantLocal 10s, wantFarm 20s, wantFarmRT 20s). With 21 older runs at 1000 s, both the uncapped median (21st of 41 sorted values = 1000) and an earliest-20 median (1000) differ from the latest-20 median of 10, so the row fails when the cap in runHistory.latest breaks. Unverified: that the row then fails against a broken cap; check by temporarily dropping the len(walls) < historyRuns bound."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/gatecli/farmrun_integration_linux_test.go#TestFarmStatusShowsHostsAndDownReason
    summary: No test drives the wait loop's move — cancelling the request it leaves, the move line, the farm going down mid-wait, or a local grant won in the loop running through runWithSlots with held slots.
    fix: "Add a tier1 integration test beside TestFarmStatusShowsHostsAndDownReason in internal/gatecli/farmrun_integration_linux_test.go, built on the same farmRig (newFarmRig, setGateKey with gateslot.SlotsKey \"1\", a local slot held as a tier0 Holder, an earlier tier0 RunRecord written with gateslot.WriteRunRecord to runLogDirOf(rig.hub.Location, true), and a farm lease held through gateslot.RequestFarmLease with a large ExpectedSeconds). Start the gate call so it waits on the farm, then end the farm's holder or stop the farm (rig.endListener or the farm server's process) while the local slot is released, and assert: the call's stderr holds the move line (\"moves its wait\"), the farm's queue report no longer lists the call's request, and the call's tier record has an empty Host with outcome passed. Drive the real farm server and listener as the existing farm tests do; no stand-in for the farm leaser, per PATTERN-test-stand-ins."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/priority.go#queueTicket
    summary: A probe in heldTickets can flock a new ticket between its creator's O_CREATE and flock, failing the acquire with a locked-by-another-holder error. The diff widens this window to every waiter and every once-a-second chooser.
    fix: "In queueTicket, take the lock on a name heldTickets skips. Open and lock `<priority>-<pid>-<n>.new` through lock.TryAcquireWriteLock, then os.Rename it to the `.lock` name while holding the lock, and store the `.lock` path in the ticket. heldTickets already skips names without the `.lock` suffix, so a probe never sees a ticket before its lock is held. If the rename fails, drop the lock and remove the `.new` file before returning the error. Unverified: that gofrs flock's lock survives a rename on every platform lym runs on; flock follows the inode on Linux."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The door is called two-way while the diff changes formats other binaries read. The pool's Holder YAML gains gate_key and every waiter now writes a .yaml description beside its queue ticket; both are read by other lym processes of the hub. farmwire.QueueReport gains hold, sent by lymfarm and read by lym.
    fix: "In _lym/landing/summary.md, section `## Merge danger`, change the line `**Door:** two-way` to `**Door:** one-way`."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/pool_test.go#TestHolders_NamesLiveHoldersAndDropsRecordsOfFreeLocks
    summary: No test asserts that a held slot's Holder record keeps the call's gate_key, the write side the chooser's per-key median of local holders depends on.
    fix: "In TestHolders_NamesLiveHoldersAndDropsRecordsOfFreeLocks (internal/gateslot/pool_test.go), set GateKey (for example \"card\") on the Holder the test acquires for slot 1, and add GateKey: \"card\" to the record its first Holders() assertion expects."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/priority_test.go#TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld
    summary: Nothing pins that dropTicket removes a waiter's own .yaml description when its wait ends; the final Waiters() check passes even if the description leaks.
    fix: "At the end of TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld (internal/gateslot/priority_test.go), after the won lease is released, list filepath.Join(pool.Dir, \"queue\") with os.ReadDir and assert the only names left are the crashed waiter's 2-1-1.lock and 2-1-1.yaml."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/gateslot/chooser_test.go#TestChooseMachine
    summary: No row covers a local holder that is no tier run (empty Tier, freeing now) or a local waiter asking for more than one slot or for every slot (Slots 0).
    fix: "Add two rows to TestChooseMachine (internal/gateslot/chooser_test.go). In the first, LocalQueue{Slots: 1} has Holders [{Slot: 1, Started: now}] with no Tier, and the expectations are wantLocal equal to the local tier0 card median alone. In the second, LocalQueue{Slots: 2} has a Waiter of the run's priority with Slots 0, so the run starts only after that waiter's run time; give the literal expected LocalFinish worked out by hand from the row's records."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-tests
    location: internal/gateslot/priority_test.go#TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld
    summary: Waiters() documents an oldest-first order, which no test pins; the only Waiters() test has a single waiter.
    fix: "In TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld, start a second waiter after the first one's description is listed, wait until Waiters() lists two, and assert the first entry is the earlier waiter (by Tier or GateKey) and the second the later."
---

### [MEDIUM] The latest-20 row cannot fail

**Location:** `internal/gateslot/chooser_test.go:412`

**Issue:** The row has 5 runs at 1000 s followed by 20 runs at 10 s.
The median over all 25 runs is 10, and the median over the earliest 20 is also 10.
A broken or reversed cap in `runHistory.latest` therefore leaves `wantLocal` at 10 s, and the row passes.

### [MEDIUM] The wait loop's move is untested

**Location:** `internal/gatecli/farmrun_integration_linux_test.go#TestFarmStatusShowsHostsAndDownReason`

**Issue:** The following parts of `placeTier`, `endWait`, `moveLine` and the `runWithSlots` held path are reached by no test:
- the cancellation of the left request;
- the move line, including its farm-down variant;
- a local grant won while the farm was a candidate.

Every row of `TestRunFarmFallsBackAndRerunsLocally` either has no farm or ties to the farm.
The farm status test waits on the farm.
The change description's limits section concedes that the move is pinned in the chooser's table alone.

### [LOW] Ticket creation races every probe

**Location:** `internal/gateslot/priority.go#queueTicket`

**Issue:** `lock.TryAcquireWriteLock` opens the file with O_CREATE, then flocks it.
A `heldTickets` probe that lists and flocks the file between those two calls makes the creator's try fail.
`queueTicket` then returns "is locked by another holder", and the acquire fails the call.
Before the diff, only lower-ranked acquirers probed higher-ranked tickets.
Now every waiter probes every ticket on each poll, and each farm-candidate run probes them all once a second.

### [LOW] Merge danger calls two-way over changed formats

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff adds `gate_key` to the pool's Holder YAML and a `.yaml` waiter description beside every queue ticket.
Every lym process of the hub reads both, whatever its binary.
It also adds `hold` to `farmwire.QueueReport`, which the farm server sends and the listener reads.
The rubric makes a `two-way` call over a changed format another binary reads a finding.

### [LOW] Holder gate_key has no round-trip test

**Location:** `internal/gateslot/pool_test.go#TestHolders_NamesLiveHoldersAndDropsRecordsOfFreeLocks`

**Issue:** `TestChooseMachine` hand-builds `Holder{GateKey}`, and no test acquires a slot with a gate key and reads it back through `Holders()`.

### [LOW] A waiter's own description removal is unpinned

**Location:** `internal/gateslot/priority_test.go#TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`

**Issue:** `Waiters()` iterates `.lock` files only, so an empty list after the wait ends holds whether or not `dropTicket` removed the waiter's `.yaml`.

### [LOW] Non-tier holder and multi-slot waiter rows missing

**Location:** `internal/gateslot/chooser_test.go#TestChooseMachine`

**Issue:** Every holder and waiter row uses `Tier: "tier0"` and `Slots: 1`.
No row reaches two branches of `localWait`: the empty-Tier branch, and the `take` path for 0 or many slots.

### [NIT] Waiters order unpinned

**Location:** `internal/gateslot/priority_test.go#TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`

**Issue:** The order matters to the chooser's simulation, which takes the waiters in turn, yet no test has more than one waiter.

## Rejected

- code-correctness finding 2 (a same-worktree, same-tier farm request of another call counted as the run's own): the change description records this identification as a deliberate design decision. `farmwire.LeaseRequest` carries no caller pid or call id, and the case needs two concurrent calls of one tier in one worktree, which would only under-estimate the farm's wait by one request.
