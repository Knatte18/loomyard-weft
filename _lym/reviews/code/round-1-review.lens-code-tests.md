```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens, checking the tests that pin each critical behaviour the diff adds.

**Critical behaviours and the tests that pin them**

1. No row-overrun stall opens while a wait is live, the case with no runs read: `TestKnockOffs_RowOverrunStall/WorkUnderWayHoldsItOffUntilTheWorkEnds/ALiveGateProcess` (`internal/dobbyengine/runstall_test.go:612-615`). Without the change the stall opens at about 2h01 and is chased by 3h01, so `requireChases(t, s, 0)` at line 637 fails.
2. No row-overrun stall opens while an agent's session reads busy: `.../AnAgentMidTurn` (`runstall_test.go:617-622`). Quiet is 0 and the wait is not live, so only the `SessionBusy` check at `runnotice.go:376` holds the stall off.
3. The time at the row still counts while the work lasts, so the stall opens on the first probe tick after the work ends and is chased `beam.halt_chase_min` later: all three cases (`runstall_test.go:638-645`). There is no chase 10 minutes after the work ends and exactly one, `overrun-Darn-Write-4`, a minute later.
4. A failed read opens no new row-overrun stall: `.../AnUnreadableAgentRead` (`runstall_test.go:623-627`). Without the `d.unreadQuiet[slug]` branch at `runstall.go:188`, the agents error leaves `atWorkRuns` empty, the stall opens and is chased, and line 637 fails.
5. A failed read keeps an already recorded row-overrun stall, which is unread and not chased that tick: **none**. In `AnUnreadableAgentRead`, `f.agentsErr` is set at line 634, before any probe tick on which the row has stood past its 90-minute bound. So no overrun stall is recorded when the read fails, and `keep(stallKindOverrun)` at `runstall.go:189` returns nothing to keep. Swap the keep for a bare skip and the test still passes. The doc states this behaviour (`doc.go:+12`, `runstall.go:140`), and so does the change description ("the recorded row-overrun stall is kept"). If it broke, a chased overrun stall would be dropped and chased again with the same key, sending a second chase or piecer. The idle stall's matching guard has its own test, `TestKnockOffs_IdleStall/AFailedAgentsReadDoesNotMakeTheEpisodeChasedTwice` (`runstall_test.go:200-216`), which shows the repository treats this as a behaviour worth pinning.

**Findings**

- MEDIUM, design. `internal/dobbyengine/runstall_test.go:623-627` (`WorkUnderWayHoldsItOffUntilTheWorkEnds/AnUnreadableAgentRead`). No test pins that a failed read keeps an already recorded, and possibly already chased, row-overrun stall. The case fails the read before any stall exists, so it covers only "opens none", and a broken keep would chase the same overrun stall twice. Evidence: `runstall_test.go:633-636` against `runstall.go:188-189`, with the precedent at `runstall_test.go:200-216`. Fix: make the read fail after the stall has opened and been chased, then clear it, and assert one chase only, `task overrun-Darn-Write-4`. That can be a row in the same table or a sibling of the idle test's case, not a new top-level test.

No narrow-test finding: the new subtest is one table of three rows inside the existing `TestKnockOffs_RowOverrunStall`, and no existing test covers the hold-off.

Tool calls: none. Throwaway repositories created: none.
