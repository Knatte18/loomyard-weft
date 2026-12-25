```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the diff, reporting findings only.

**Functions and branches, with the case run**

- `SleepSlack`:
  - Base 0 gives 6, so a measured 4 passes. Correct.
  - Base 12 gives 12, so in `lowerCounts` no baseline of 12 or less is ever lowered (before: 9.9). See F4.
- File length marker, new untracked file of 1080 lines: `cardChanges` reads `ls-files --others`, so `*.go` matches and the guard step runs it. Correct. An unreadable merge base runs every watched test. Correct.
- `needsPeer`:
  - Guard step with a guard package: needs a peer. Correct.
  - Run left empty by the green record: no peer. Correct.
  - Vet step: I did not read its command. `holdsNoTierTest` is false when the command lacks `{test_targets}`, so it then still asks for a peer.
- `holdsNoTierTest`:
  - Empty invocations, a builds-first run and unread tests all give false. Correct.
  - Cancelled or failed listing: `tierTestTargets` returns the targets, so false. Correct.
  - Testless package: true, matching `narrowedSteps`, which then runs neither vet nor test. Correct.
- `farmBar`, testless run: it takes the local path and runs no command. Correct.
- `namePassedOver`:
  - Two peers, one refusing: one line, and no repeat for the same cause. Correct.
  - One peer whose refusal arrives late: wrong text. See F2.
- `decideRoute` with `faultedMachine`:
  - Another peer up: the faulted machine is left out. Correct.
  - No other peer up: it is used again. Correct.
  - A down peer has an empty view and is no candidate anyway. Correct.
- `handOver`:
  - Auto call: false, so the run goes local as before. Correct.
  - Pending peer: kept once, then marked failed. Correct.
  - Peer already back on a new connection: wrong. See F1.
- `placeRun` and `rerunOnPeer` loops: each peer is handed over once and then failed, and `awaitPeers` answers `RouteFail` once all are failed. Both end. `localOnly` and a cancelled call exit. Correct.
- `runFarm`, repeated crash:
  - Different machine: becomes a judged failure. Correct.
  - Same machine: stays a farm fault with no fixer. Correct.
- `judgeRepeatedCrash`: exit code stays non-zero, `noVerdict` is cleared and `faultedOnFarm` is false. Correct.
- `toolchainCrash`:
  - Compiler panic under `go vet`: matched. Correct.
  - Compiler panic under `go test -json`: the package failure has no test name, so `testFailures` drops it and the check is still reached. Correct.
  - Internal compiler error with no panic: "". Correct.
  - Test binary panic with no toolchain frame: "". Correct.
- `markToolchainCrash`, empty toolchain version: falls back to the PATH wording. Correct.
- `readWorktreeContent` and `contentDigest`:
  - Deleted file, rename (both paths) and non-regular file. Correct.
  - Parent directory replaced by a file: error. See F5.
- `changedFiles`: committed, committed with the same content, reverted, untracked, and edited again. All correct.
- `recordFixerStart`, failed content read or write: logged, and the text then says "unknown". Correct.
- `fixerChangesText`: missing start file, read error, no change. Correct.
- `runWithFixer`, earlier changes: appended after the re-run and not when abandoned. A refusal's empty stderr is judged before the append. Correct.
- `settleLiveFixer`:
  - Successful wait: text returned. Correct.
  - Failed wait or fixer off: changes lost. See F3.
- `fixAndRerun`:
  - Dead fixer: files named. Correct.
  - Failed wait and failed stop: the record stays live and the next call settles it. Correct.

**Findings**

**F1. MEDIUM, design, `internal/gatecli/farmroute.go` `handOver` (about lines 209-224)**
- Summary: a lease withdrawn by a drain still fails the call when the peer is already back by the time the call notices.
- `handOver` keeps the peer only if `pendingFarm` holds at one read made after the attempt failed.
- The refusal is read only inside `FarmLease.Run` (`lymnet/farmlisten/lease.go:136-150`). That comes after dependency gathering and tree preparation (`farmattempt.go:560-690`).
- Case: a kept-off or farm-pinned call with one peer.
  1. The lease is granted, and the listener drains during gathering.
  2. Another call starts the new listener and the farm reconnects.
  3. `Run` returns the drain refusal, and `peerFarms()` reads the farm as up.
  4. `pendingFarm` is false, so `failed[peer]` is set and `awaitPeers` answers `RouteFail`.
- `forgiveReconnected` is not reached on that path (`farmchoice.go`, `placeTier` start).
- This is the issue 540 failure the record asks to remove.
- `lostBriefly` (`farmchoice.go:279-309`) already covers it for lease requests with `view.since.After(started)`; `handOver` has no such check.
- Fix: also keep the peer once when its farm's `view.since` is later than the grant. The test `withdrawnByADrain` covers only the still-draining read.

**F2. LOW, design, `internal/gatecli/farmchoice.go` `placeTier`, the `else { e.namePassedOver(run, farms) }` branch (about line 231)**
- Summary: the line says a peer is passed over and the run "goes to another host" when the run in fact stays with that peer.
- Case: a kept-off run with one peer, whose lease request fails and whose refusal reaches the report late.
- `lostBriefly` re-reads `farms`, sees the refusal and returns true, so `marked` is false. `namePassedOver` then prints the line for the only peer.
- The run then waits for that same peer and asks it again. The row `AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate` drives this path with two requests to that peer, and does not check stderr.
- Fix: name a peer only when the current decision holds another candidate.

**F3. LOW, design, `internal/gatecli/detachfixer.go` `settleLiveFixer`, stop path (about lines 226-240)**
- Summary: a live fixer of an earlier run that is stopped has its file changes reported nowhere.
- When `awaitFixer` errors, or the card fixer is off, the strand is stopped, the record is marked dead and `changes` is "".
- Its edits may be in the worktree, and `fixer-start.json` of that run exists. `fixAndRerun` does report the files after the same failed wait.
- The record asks for the changed files "from the tree itself".
- Fix: with the kit on and a `ReportPath`, compute the same text after the stop.

**F4. LOW, consistency, `internal/gateslot/baseline.go:141`**
- Summary: the new comment "base is itself the least of several samples" is false for the sleep baseline.
- `foldPackage` sets a first baseline from one measurement, and `lowerCounts` (line 372) lowers it only past `SleepSlack`.
- With the new slack a sleep baseline of 12 or less is never lowered, so it stays the first sample. The commit message of 9374cce5c states the same cause.
- Fix: say that the base is one sampled value.

**F5. NIT, design, `internal/gatecli/fixerchanges.go` `contentDigest` (about line 61)**
- Summary: replacing a directory with a file turns the whole list into "unknown".
- For a deleted `a/b` where `a` is now a file, `Lstat` returns ENOTDIR, which `errors.Is(err, fs.ErrNotExist)` does not match. The error fails the whole read.
- Fix: treat ENOTDIR as no file.

**Tool calls**
1. `finishTierRun` and the uses of `record.Failures`: context lacked whether a build failure blocks `toolchainCrash`.
2. `foldPackage` in `baseline.go`, with a search for the lease client: context lacked how a sleep baseline is set.
3. `cardChanges` and `impactset.ChangedPaths`: context lacked whether untracked files reach the watch patterns.
4. `observePackageOutcome` and `testFailures`: one hop from call 1, to see whether package failures are recorded.
5. `FarmLease.Run`: context lacked when a withdrawn grant is noticed.

I created no throwaway repository.
