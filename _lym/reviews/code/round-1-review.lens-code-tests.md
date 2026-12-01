```yaml
lens: code-tests
outcome: reported
```

Lens code-tests — per behaviour, the test that pins it:

1. Median of tier+gate key — `TestChooseMachine/MedianOfTheTierAndGateKey`.
2. Fallback to every key below 3 — `…/FewerThanThreeOfTheKeyTakeEveryKeyOfTheTier`.
3. Fallback to the other host's figure — `…/NoRunOnTheFarmTakesThisMachinesFigure`.
4. No runs anywhere → equal — `…/NoRunAnywhereTakesTheTwoAsEqual`.
5. Only the latest 20 runs count — **none** (the row named for it passes without the cap; F1).
6. Exclusion of no-verdict, carried, abandoned, build, command-less — `…/RunsWithNoVerdictCountAsNone` (each exclusion pinned individually: any one failing drops the farm median to 25.5).
7. Free slow vs busy fast, both ways — `FreeSlowMachineBeatsBusyFastOne`, `BusyFastMachineThatFreesFirstWins`.
8. Local tickets higher/equal ahead, lower and own not — `TicketsOfTheRunsPriorityOrAboveWaitAhead`.
9. Other-priority call behind Other waiters — `OtherPriorityCallWaitsBehindOtherPriorityWaiters`.
10. Holder above a lowered count blocks nothing — `HolderOfASlotAboveALoweredCountBlocksNone`.
11. Non-tier holder (empty Tier) frees now (`chooser.go:165`) — **none** (F5).
12. Multi-slot / slot-0 waiters in the simulation — **none** (F5).
13. Farm requests of priority or above ahead, lower and own not — `FarmRequestsOfTheRunsPriorityOrAboveWaitAhead`.
14. Farm hold until last holder ends — `FarmHoldWaitsAheadUntilItsLastHolderEnds`.
15. Tie to the farm — `EqualFinishesGoToTheFarm`.
16. 10 % margin both ways, at the 9 %/10 % boundary — the four `Waiting…` rows.
17. No farm candidate → local — `NoFarmCandidateWaitsLocally`.
18. `FarmRunTime` reported — every row's `wantFarmRT`.
19. Every waiter (incl. Other) holds a ticket + description; crashed waiter's unheld ticket uncounted — `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`.
20. `Waiters()` oldest-first order — **none** (single waiter; F6).
21. `dropTicket` removes the waiter's own description — **none** (F4).
22. Stale unheld ticket of any rank removed with description — `TestAcquire_UnheldTicketOutranksNobodyAndAStaleOneOfAnyRankIsRemoved`.
23. Holder record carries `gate_key` (`tierHolder`, `pool.go`) — **none** (F3).
24. `QueueReport.Hold` wire key — `TestDecodePairing` tag list (+ chooser hold row).
25. `listenerLeaser.Farm` reads the queue report and the chooser picks the farm while local is busy; wait record/phase name the farm — `TestFarmStatusShowsHostsAndDownReason` (via `waitHosts[false] == rig.machine`).
26. Farm request sends `ExpectedSeconds` from the choice (`farmchoice.go:170`) — **none** (the status test sends its own request with 9 s).
27. Wait loop: move cancels the left request (`endWait`), grant during cancel kept, move line / farm-down move line, once-a-second re-weigh, farm going down mid-wait moves local, unreadable pool → farm / stay — **none** (F2).
28. Local grant from the wait loop runs through `runWithSlots(held)` with the wait's times — **none** (F2).
29. Farm fallback through the new loop — `TestRunFarmFallsBackAndRerunsLocally` rows.
30. `longWait` per host: split call counts nowhere (`CallWhoseTiersRanOnTwoHostsCountsNowhere`), longer median decides (`LongerOfTheHostsMediansDecides`), per-host min 3 (`HostWithFewerThanThreeCallsHasNoFigure`), no-verdict left out (`AttemptsWithNoVerdictAreLeftOut`) — each row fails if its branch is removed.
31. daemonwakeups file list — the guard's own scan.

**Findings**

F1 — MEDIUM, consistency — `internal/gateslot/chooser_test.go:112-116` (row `OnlyTheLatestTwentyRunsCount`): the row cannot fail when the latest-20 cap breaks. 5 runs at 1000 s then 20 runs at 10 s: without the cap the 25 values have median 10; taking the earliest 20 instead gives 5×1000+15×10, median 10 as well. Fix: use at least 21 older runs of a large wall (e.g. 25×1000 then 20×10) so the uncapped median flips. Evidence: `chooser_test.go:112`, `chooser.go:242` (`latest`).

F2 — MEDIUM, design (coverage gap) — `internal/gatecli/farmchoice.go:279-321` (`placeTier`/`endWait`/`moveLine`) and `internal/gatecli/run.go:791-797` (held path): no test drives a move that cancels the left request, a grant kept during cancellation, a farm going down mid-wait moving the wait local (with the farm-down line), or a run's own local grant running through `runWithSlots` with held slots. The change description concedes the move is pinned only in the chooser table; every integration row ends on the farm or before `placeTier`. Evidence: `farmroute_integration_linux_test.go:98-126` (all rows either no farm or tie to farm), `farmrun_integration_linux_test.go:491-505` (waits on farm), `_lym/landing/summary.md` "Limits a reviewer should weigh".

F3 — LOW, design (coverage gap) — `internal/gateslot/pool.go:86` / `internal/gatecli/run.go:984-988`: no test asserts a held slot's Holder record carries `gate_key`, or that `tierHolder` sets it from the call's gate. `pool_test.go:201-235`'s `Holders()` assertions predate the field; the chooser test hand-builds `Holder{GateKey}`. Evidence: grep for `GateKey` across gateslot/gatecli tests finds only chooser and Waiter rows.

F4 — LOW, design (coverage gap) — `internal/gateslot/priority.go:773-785` (`dropTicket`): nothing pins that a waiter's own `.yaml` description is removed when its wait ends; `TestWaiters` checks only that `Waiters()` is empty afterwards, which holds even if the yaml leaks, since the `.lock` is gone. Change description claims "the ticket is gone once the wait ends", untested for the description file. Evidence: `priority_test.go:94-96`.

F5 — LOW, design (coverage gap) — `internal/gateslot/chooser.go:164-174`: no `TestChooseMachine` row covers a holder with empty `Tier` (frees now) or a waiter asking for more than one slot or 0 (every slot). Evidence: every holder/waiter row in `chooser_test.go:98-460` uses `Tier: "tier0"`, `Slots: 1`.

F6 — NIT, design (coverage gap) — `internal/gateslot/priority.go:884` (`Waiters()` oldest-first sort): the order is documented but untested; the only `Waiters()` test has one waiter. Evidence: `priority_test.go:71-82`.

Tool calls:
1. Grep of tests for `GateKey`, `ExpectedSeconds` and move-loop names — the manifest did not show which tests assert the holder gate key, sent expected seconds or a move.
2. Read `farmrun_integration_linux_test.go:470-560` and `pool_test.go` `Holders()` assertions — the manifest held only the status test's diff hunk, not its assertions.
