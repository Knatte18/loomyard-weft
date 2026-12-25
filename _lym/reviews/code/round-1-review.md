---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/farmroute.go:208
    summary: "A lease a draining listener withdrew still fails the call when the farm is already back on the new listener by the time the call notices, since handOver keeps the peer only while it reads as pending"
    fix: "In handOver (internal/gatecli/farmroute.go) take one more parameter, granted time.Time, the moment the farm attempt began. Read the farm once, `farm := farmNamed(e.peerFarms(), peer)`, and make the second case `!handedOver[peer] && (pendingFarm(farm) || farm.err == nil && farm.view.since.After(granted))`, the test lostBriefly in farmchoice.go already makes for a lease request. In placeRun and in rerunOnPeer take `granted := time.Now()` right before the e.runFarm call and pass it. State in handOver's doc comment that a peer back on a connection made since the attempt began also stays a candidate once. Extend TestPlacement in internal/gatecli/farmchoice_test.go with one row beside ALeaseADrainingListenerWithdrewIsAskedForAgainOnceTheListenerIsBack, whose farm script reads up at once after the first grant with a view.since later than that grant; it wants wantRequests {2, 0} and wantHalt true. The existing rows arranged by leasesThatRunNothing keep a zero view.since, so their request counts of one stay right."
  - id: F2
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/farmchoice.go:258
    summary: "namePassedOver says a run goes to another host when the refusing peer is the only one and the run goes on waiting for it"
    fix: "Give namePassedOver the current route decision (farmcore.RouteDecision) as a parameter, and skip a refusing farm unless `decision.LocalCandidate` is true or decision.Candidates holds a name other than farm.peer. Pass `decision` at both calls in placeTier (lines 142 and 232). At the second call the decision was taken before lostBriefly read the farms again, so it can still list the refusing peer itself, which is why the test is for another name and not for a non-empty list. Say in the doc comment that a peer is named only while another host can take the run. In TestPlacement set wantSilent on the row AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate if that row prints nothing else to standard error; that it prints nothing else is unverified."
  - id: F3
    severity: LOW
    class: scope
    origin: "lens:code-correctness"
    location: internal/gatecli/detachfixer.go:227
    summary: "When the wait on an earlier run's live fixer fails, that fixer is stopped and recorded dead, and the files it changed are named nowhere"
    fix: "In settleLiveFixer, after the stop and store.markTerminal have succeeded, compute the text when `on && live.ReportPath != \"\"`: `changes = detachRun{dir: filepath.Dir(live.ReportPath)}.fixerChangesText(kit, \"the files changed since the cold fixer of an earlier run started\")`, and return it in the last return statement in place of \"\". runWithFixer already appends the returned text. Hold the description in one place, since the successful wait uses the same words. With the card fixer off, kit is the zero value and its content function is nil, so that path must stay without the text; add that case to the sentence of the doc comment that says when changes is empty."
  - id: F4
    severity: LOW
    class: consistency
    origin: "lens:code-correctness"
    location: internal/gateslot/baseline.go:141
    summary: "SleepSlack's comment says the base is the least of several samples, but a small sleep baseline is the first measurement and is never lowered"
    fix: "Replace the comment line \"base is itself the least of several samples, so a small base says little of the package's usual sleep.\" with one that holds, such as \"base is itself a sampled value, so a small base says little of the package's usual sleep.\" foldPackage takes the first measurement as the baseline, and lowerCounts lowers the sleep time only past this slack, which no measurement can pass at a base of 12 or less."
  - id: F5
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gatecli/farmdoc.go:128
    summary: "The inserted sentences leave \"So does a build step that read a damaged file\" following \"is a failure of the code\", so the package doc states the opposite of what the code does"
    fix: "Replace the line \"So does a build step that read a damaged file of the farm's build cache.\" with \"A build step that read a damaged file of the farm's build cache judges no code either.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: docs/gate-farm.md:1002
    summary: "The doc says a crashed run is always repeated on another host, but a call kept off the hub's machine repeats it on the same farm machine while no other peer is up"
    fix: "Replace the sentence \"The run is repeated on another host before any fixer runs, and the output names the machine and its toolchain.\" with three, one per line: \"The run is repeated before any fixer runs, and the output names the machine and its toolchain.\" \"The repeat goes to another host, or to the same farm machine when the call keeps off the hub's machine and no other peer is up.\" \"A crash repeated on that same machine is a farm fault.\""
  - id: F7
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/gateslot/runlog.go:140
    summary: "The doc of RunRecord.ToolchainCrash says every crashed farm attempt carries the mark, but judgeRepeatedCrash clears it on a crash a second machine repeats"
    fix: "Add one comment line to the ToolchainCrash field in internal/gateslot/runlog.go: \"It is unset on a rerun whose crash repeats one on another machine, which is a failed run.\""
  - id: F8
    severity: NIT
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/fixerchanges.go:62
    summary: "A path whose parent directory became a file makes the whole list of changed files read as unknown"
    fix: "In contentDigest make the first case `case errors.Is(err, fs.ErrNotExist), errors.Is(err, syscall.ENOTDIR):` and import syscall, which other untagged files of the package such as run.go already import. os.Lstat of `a/b` where `a` is a regular file returns ENOTDIR, which fs.ErrNotExist does not match."
---

The diff builds what the six goal points ask for, and no finding blocks it.
The changed code ran on the farm machine septim: `tier0` over `internal/gatecli`, `internal/gateslot` and `cmd/lym` passed with 2170 tests and no failure,
and a `tier1` run of the changed test functions of `internal/gatecli` passed with 109.

### [MEDIUM] A withdrawn lease can still fail the call after a fast listener restart
**Location:** `internal/gatecli/farmroute.go:208`
**Issue:** `handOver` keeps a peer as a candidate only when `pendingFarm` holds on one read made after the attempt has failed.
The call reads the listener's refusal only inside `FarmLease.Run`, which comes after the dependencies and the tree delta have been prepared (`internal/gatecli/farmattempt.go`, `lymnet/farmlisten/lease.go`).
If the listener drains during that preparation and another call has started the new one, the farm reads as up again when `handOver` looks.
The peer is then marked failed, `awaitPeers` answers `RouteFail`, and a farm-only call with one peer fails.
That is the drain failure of issue 540, and this hub has one peer.
`forgiveReconnected` does not help, since `placeTier` reaches it only after a failed lease request.
`lostBriefly` already guards the lease request with the connection's start time; the hand-over lacks the same check.
The test row `withdrawnByADrain` covers only a farm that still reads as draining.

### [LOW] The pass-over line can name the peer the run stays with
**Location:** `internal/gatecli/farmchoice.go:258`
**Issue:** After a failed lease request, `lostBriefly` reads the farms again and may find a late refusal, so the peer is not marked as failed.
The new `else` branch in `placeTier` then prints that the run "goes to another host".
With one peer and a run kept off this machine, the run waits for that same peer and asks it again.
The row `AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate` drives this path and does not check standard error.

### [LOW] The edits of a stopped earlier fixer are not reported
**Location:** `internal/gatecli/detachfixer.go:227`
**Issue:** When `awaitFixer` fails on the live fixer of an earlier run, `settleLiveFixer` stops it, records it dead and returns no text.
The gate then runs over whatever that fixer left, and no later call reports it, because the record is no longer live.
`fixAndRerun` does report the files after the same failed wait.
Goal point 539 asks for the files a cold fixer changed, read from the tree.

### [LOW] The comment on `SleepSlack` gives a false reason
**Location:** `internal/gateslot/baseline.go:141`
**Issue:** `foldPackage` takes the first measurement as the baseline, and `lowerCounts` lowers the sleep time only when it falls by more than the slack.
At a base of 12 or less the slack is at least the base, so such a baseline stays the first sample and is not "the least of several samples".
The wider allowance itself is what the goal point asks for.

### [LOW] The package doc now says a damaged build cache fails the code
**Location:** `internal/gatecli/farmdoc.go:128`
**Issue:** "So does a build step that read a damaged file of the farm's build cache" used to follow the sentence ending "judges no code".
It now follows "is a failure of the code".
The code gives such a run no verdict (`farmcore.EndCacheFault` in `internal/gatecli/farmattempt.go`).

### [LOW] The farm doc promises another host without its limit
**Location:** `docs/gate-farm.md:1002`
**Issue:** `decideRoute` falls back to the machine that crashed when no other peer is up, for a call that keeps off the hub's machine.
The row `ARerunTakesTheMachineThatFailedItsFirstAttemptWhenNoOtherIsUp` holds that behaviour.
The sentence states the repeat on another host with no such limit, though an earlier line of the same section has it.

### [NIT] The record field's doc misses the repeated crash
**Location:** `internal/gateslot/runlog.go:140`
**Issue:** `judgeRepeatedCrash` sets the outcome to `failed` and clears `ToolchainCrash`, so not every farm attempt with a crashed toolchain program carries the mark, as the field's doc says.

### [NIT] A directory replaced by a file loses the whole list
**Location:** `internal/gatecli/fixerchanges.go:62`
**Issue:** `os.Lstat` returns `ENOTDIR` for a path below a regular file, which `fs.ErrNotExist` does not match.
`readWorktreeContent` or `changedFiles` then fails, and the report says the changed files are unknown.

## Focus questions

- **Retry loops and exclusion of the hub's machine:** both loops end, since a peer is handed over once and then marked as failed.
  `rerunOnPeer` takes no local slots, and an `auto` call still goes to the hub's machine as before.
- **Build mismatch and drain:** a refusing peer is passed over and named, and a run goes to another peer or waits, bar F1 and F2.
  A draining listener already finishes each run whose tree has arrived (`startDrain` in `lymnet/farmlisten/drain.go`), so it needs no change.
- **Crash classing:** a test binary's own panic is not taken for a toolchain crash, and an internal compiler error that names no panic stays a failure.
  With no second machine, a crash that repeats is a farm fault, so no fixer starts.
- **A run that needs no peer:** `holdsNoTierTest` agrees with `narrowedSteps`, which starts neither vet nor test for such a run.
  Builds-first runs and unread test sets keep asking for a peer, and so does a vet step.
- **Files a fixer changed:** committed, uncommitted, reverted, renamed, deleted and untracked files come out right, bar F3 and F8.
- **Sleep allowance:** the one baseline test and the documents still hold. The slack at a base of 100 moves only from 30.1 to 30.6.
- **File length guard:** the `card` scope reads untracked files too, so a new uncommitted file is counted.
  The marker, the pattern and the PATTERN texts agree.
- **Tests:** the new cases are rows or assertions in existing tests.
  No test drives the branch of `runFarm` that calls `judgeRepeatedCrash`; the classification on each side of it is tested.

## Rejected

- Lens code-scope F1, a farm that names no peer is passed over without a line: that cause belongs to a build from before farms named their peer.
  An ordinary build mismatch arrives as a refusal through `BuildDown` in `internal/gatecli/farmleaser.go`, which the line does name.
- Lens code-scope F2, its second path, where both the wait and the stop of a fixer fail: the fixer may still be running and its record stays live, so the next call settles it and reports the files.
  Its first path is F3.
- Lens code-scope F3, the `batch` key in the guard's marker: that key has the scope `card` and gates the same cards once the last one is done, so the guard there serves the same goal point.
- Handler, a run with no test of its tier takes local slots to run nothing: every run a bar keeps off the farm does so, and the goal point asks only that it needs no peer.
