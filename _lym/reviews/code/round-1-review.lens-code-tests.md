```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Per critical behaviour, the test that pins it**

1. The bar runs no `#()` job, so a redraw starts no process. This is the bug the run fixes. Pinned by `TestStatusFormats_RunNoJob` (internal/reedengine/bar_test.go, diff 006 lines 1227–1237).
2. The toggle formats read the pushed session options `@lym_slack_state` and `@lym_autonomy_state`. Pinned by `TestStatusFormatActions_TogglesFollowTheFollowButton` (bar_test.go, diff 006 lines 1216–1222).
3. A push sets only the fields that changed, sets every field from an unknown state, and sends nothing for a session that left. Pinned by `TestBarStatePushes_SetOnlyTheFieldsThatChanged` (internal/reedengine/barstate_test.go).
4. The push loop runs at once, backs off from base to ceiling, runs at once on a signal, and holds a signal to the floor. Pinned by `TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal` (internal/reedcli/barpush_test.go).
5. A Slack toggle click asks for a bar refresh for the hub. Pinned by the `refreshRequests` assertion in `TestToggle` (internal/slackcli/toggle_test.go, diff 008 lines 2149–2151).
6. `stepAutonomy` returns the hub path that the autonomy click's refresh uses. Pinned by `TestStepAutonomy_WritesTheLevelOfTheBeamItRunsIn` (autonomytoggle_integration_test.go, diff 003 lines 197–199).
7. The sync field text is unchanged now that the verb is a function. Pinned by `TestCommand_PushStatusAndSyncStatusFlow` through `requireLine` (pushsyncstatus_integration_test.go, diff 004 lines 342–344).
8. The Slack state line text is unchanged now that the verb is a function. Pinned by `TestBarLine` (toggle_test.go, diff 008 lines 2135–2142).
9. The beam.autonomy level maps to the autonomy word the toggle draws. **No test.** Before the diff, the `wantWord` column of `TestAutonomyToggle` held it; the diff removes that column and no test covers `autonomyToggleWords` or `autonomyStateLine` (grep finds no `_test.go` reference). See finding 1.
10. A failed set in `PushBarState` keeps the old value, so the next push sets it again, and departed sessions drop out of the held state. **No test.** It is display only and no record is touched, so it is not critical and gets no finding.
11. `enterSession` derives `orchDir` from the button place. **No test.** Display only, not critical, no finding.

**Considered, not a finding**

The `barSources` stand-ins in barpush_test.go return text shaped like slackcli's ("slack-on away-off") and a made-up sync line. `runBarPush` and `composeBarState` only pass these strings on and compare them for equality; they never parse them. That is the "value the code under test never interprets" exemption in PATTERN-test-stand-ins, so it is no violation.

The diff adds no narrow tests that one broad test should hold: each new test covers its own behaviour.

**Findings**

1. MEDIUM, class `consistency`: removed check on the autonomy word map.
   - **Location:** internal/beamcli/autonomytoggle_test.go:17–31, and internal/reedcli/barpush.go:558–581.
   - **Summary:** The diff drops the `wantWord` assertions (`autonomyToggleWord` gave "autonomy-off", "autonomy-halts" or "autonomy-full" for each level) when it moves the map to `autonomyToggleWords` in reedcli. No test now pins the map or `autonomyStateLine`, and no commit in the range carries a `Loosened-Check:` trailer.
   - **Why it matters:** The rubric's "Loosened checks" bullet applies. If the map were wrong, an orch at full would show the wrong toggle with no failing test.
   - **Evidence:** diff 003 lines 237–252 remove the assertions; diff 005 lines 558–563 add the moved map; grep finds no `_test.go` reference to `autonomyStateLine` or `autonomyToggleWords`.
   - **Fix:** Move the dropped level-to-word rows into a test of `autonomyToggleWords` in reedcli, or into a broad test that already runs `autonomyStateLine` over a real worktree.

**Tool calls**

1. grep of `_test.go` files for `autonomyStateLine`, `autonomyToggleWords`, `productionBarSources`, `PushBarState`, `RequestBarRefresh` and `orchDir`. My context did not show whether any test outside the diff covers these symbols.

I created no throwaway repositories.
