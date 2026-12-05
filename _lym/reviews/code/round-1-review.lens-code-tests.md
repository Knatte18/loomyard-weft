```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Behaviours the diff adds or fixes, and the test that pins each**

1. **A build whose shell never started stays undone, so the next shared-build tier runs it** (`internal/gatecli/build.go:61-64`). This broke before. A break would let a tier run with no build, which can land wrong code.
   - Pinned by `TestBudgetRerunOnLocalSlots_ARefusedBuildLeavesTheBuildToTheNextSharedBuildTier` (`internal/gatecli/budget_test.go:241-285`).
   - It goes through `rerunOnLocalSlots` and then `runListed`, which is the path the board entry's Idea asks a test to confirm.
   - On the code before the fix, the first call sets `buildDone`. The second tier then skips the build, runs `exit 0` and does not halt, so `!end.halt` makes the test fail. It catches the regression.
   - It leaves nothing behind: every directory is a `t.TempDir`, it runs at tier 0, and the Windows skip covers the POSIX command.
2. **A build whose shell started and then failed or timed out still marks the build done and blocks later tiers.** The diff keeps this behaviour.
   - Pinned by the existing `runBuild` table test (`internal/gatecli/tierrun_test.go:255-296`, the `buildFailure` assertion).
   - Also pinned by the blocked-record check in `internal/gatecli/farmroute_integration_linux_test.go:468`.
3. **A refused build halts the call with the way forward.** Unchanged, and pinned by `internal/gatecli/test_integration_test.go:1267`.
4. **A handoff naming fewer slots joins the running server, which keeps its larger count.** This is the fix for the defect where two hubs replaced each other's server.
   - Pinned by the `TestHandoff` join row: `ConnectFarm(..., 2, ...)`, then a second start with `-slots 1`, which asserts exit 0 and `Farms[0].Slots == 2` (`internal/farmserve/handoff_integration_linux_test.go:85-103`).
   - It would fail under the old rule `!= own`, which would drain the server.
5. **A handoff naming more slots drains the running server.** Pinned by the `TestHandoff` drain row `AHandoffOfMoreSlotsDrains…` (`internal/farmserve/handoff_integration_linux_test.go:120-123`).
6. **The hub side counts a farm that offers more slots as connected, so `start` starts nothing.**
   - Pinned by the new `TestOffersSlots` row `MoreSlotsAnotherHubNamed` (`internal/gatecli/farm_test.go:587`).
   - The `FewerSlots` and `NoConfiguredCount` rows cover the other two branches.
   - The new case went in as a row, not a test of its own, which is what the repository's test rules ask for.
7. **A handoff naming no count joins a server of any count.** No test pins it any more.
   - At the review base, the join row covered it: the first server offered `DefaultSlots+1` and the second start named none.
   - Under the new rule `handoff.Slots > s.opts.Slots`, zero is no separate branch, and a break would not be critical.
   - This is a single case, so it is no finding.
8. **The `farmSlotsLine` text in `pair` output and the `farm_slots` key.** Only an operator reads this output and no code consumes the key, so it needs no test and this is no finding.

**Narrow-test check**

The new budget test could have been one more row in the `runBuild` table test (`internal/gatecli/tierrun_test.go:255`), asserting `buildDone` false after a refusal. But the board entry's Idea asks for a test of the rerun path itself, and that table never reaches `rerunOnLocalSlots`, so the separate test is justified and this is no finding.

**Findings**

None.

**Tool calls**

1. `grep` for existing refused-build tests, and a read of `internal/gatecli/tierrun_test.go:255-300`. I needed this to tell whether an existing test already covers the refused build, or could hold the new test as a row, and my context lacked both.

**Throwaway repositories created**

None.
