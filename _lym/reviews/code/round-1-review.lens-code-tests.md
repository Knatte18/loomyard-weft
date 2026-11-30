```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, name the test that would fail if it broke.

**Per behaviour, the test that pins it**

- `Capacity` has no 5×2 cap: `TestCapacityAndGrid` (3840×2160 and 100×100 rows).
- `GridFor` uses the fewest rows, spread evenly: `TestCapacityAndGrid` grids table.
- Plan counts only the hub's windows: `TestPlan` rows `WindowsOfNoHubTakeNoRoom` and `AHomeFullOfWindowsOfNoHubDoesNotOverflow`.
- Plan finds a home by name, then by position, once its id is gone: `TestPlan` rows `AHomeIsFoundByItsNameOnceItsIDIsGone` and `AHomeIsFoundByItsPositionOnceItsIDAndNameAreGone`.
- `homeIn` with a duplicate name falls through to position: **none**.
- A home past the last desktop is created under the remembered names: `TestPlan` row `AHomePastTheLastDesktopIsCreatedUnderTheRememberedNames` and flow row `AHomeOnAGoneDesktopIsCreatedAgain`.
- `next` from the last desktop creates one: `TestPlan` row `NextFromTheLastDesktopCreatesTheNextOne` and flow row `NextFromTheLastDesktopCreatesTheRunDesktop`.
- A home that needs creating does not wait for the parent: `AHomeOnAGoneDesktopIsCreatedAgain` (asserts no sleeps).
- Flow create-once guard ("KWin did not create the desktops"), and a `CreateDesktops` error: **none**.
- `StandInAnchor`: `TestStandInAnchor`, and flow row `AStandInAnchorIsTheDesktopOfTheParentsShownWindow` for the wiring and homeless.
- A window that did not show is retried: `AWindowShowingLateIsPlacedOnALaterAttempt` and `AWindowThatNeverAppearsIsTriedEveryAttempt`.
- A busy lock is retried, with a fresh budget each attempt: **none**. `ALockHeldPastTheBudget` checks only the warning.
- The parent deadline is shared across attempts: **none**. `EveryReturnSharesOneParentBound` covers one attempt only.
- `WhenPlaced` runs only for a placed window, before the command: `WhenPlacedRunsBeforeTheCommandForAPlacedWindowOnly`.
- `updatePlaces` writes back id, name and position: `TestUpdatePlaces_HomesFollowTheirDesktops`.
- Retile counts only hub windows: retile row `WindowsOfNoHubTakeNoRoom`, plus the updated `ADriftedWindowGoesBackToItsZone`.
- Retile resolves a home by name or position (`planRetile`, `leftReason`), and `recordRetiled` writes back name and position: **none**.
- `RegridAfterClose`:
  - back-off: `TheDesktopTheWindowLeftIsBuiltAgain`
  - entry that took a newer window: `AnEntryThatTookANewerWindowBuildsNoGrid`
  - cancel: `AnEndedContextBuildsNoGrid`
- `Regrid`:
  - order and grid: `TheDesktopTheWindowLeftIsBuiltAgain`
  - left-out windows (off, minimized): `WindowsLeftOutKeepTheirZoneAfterTheOthers`
  - standing grid: `AStandingGridIsLeftUntouched`
  - gone or empty desktop: `ADesktopThatIsGoneOrHoldsNoWindowOfTheHubIsLeftUntouched`
  - unsettled window and lock-busy error: **none**
- `SpawnWatch` registers under `HubOwner` as `RoleWindowWatch`: **none**. `Spawn` has the matching check in `placewindowchild_integration_test.go:100`.
- The `watch-window` verb, `watchPlacedWindow` and `regridAfterWindowCloses` wiring (prime resolution, `retileFlow`, pre-run skip): **none**.
- `DesktopsScript` input: `TestDesktopsScript_CarriesEachDesktopToCreate`.
- `Runner.CreateDesktops` on a live KWin: `TestContract_TheRealKWinCreatesADesktop`, tier 3, run by hand.
- Fixture changes in existing retile and flow tests: still check what their names state, and no assertion is loosened. `AWindowThatNeverAppears` and `OneLockBudgetCoversEveryAcquire` pin one attempt and keep their checks.

**Findings**

1. MEDIUM / design. `internal/kwinplace/flow.go:261`. The lock-busy retry is untested. A busy placement lock is retried with a fresh budget each attempt, but no test would fail if the busy error stopped being transient or the budget were not reset. `ALockHeldPastTheBudget` (`flow_test.go:396-409`) asserts only the final warning. `OneLockBudgetCoversEveryAcquire` forces `placeAttempts = 1` (`flow_test.go:411-413`).
2. MEDIUM / design. `internal/kwinplace/child.go:43-63`. Nothing tests that `SpawnWatch` registers the watch under `runproc.HubOwner` as `RoleWindowWatch`. That registration is what lets the watch outlive a run's teardown. `Spawn`'s registration is pinned at `internal/reedcli/placewindowchild_integration_test.go:100`. No test file names `RoleWindowWatch`, `WatchVerbName` or `watch-window` (grep).
3. LOW / design. `internal/reedcli/watchwindowchild.go:66-77` and `internal/reedcli/placewindowchild.go:115,123-135`. The watch's CLI wiring is untested: the verb resolving the prime and building the retile flow and request, and `place-window` starting the watch only through `WhenPlaced`. The grep above found no test.
4. LOW / design. `internal/kwinplace/flow.go:322-330`. Two paths are uncovered:
   - Desktops still missing after a create; the "KWin did not create the desktops" error never fires, since the harness's `CreateDesktops` always adds them (`flow_test.go:527-534`).
   - A failed `CreateDesktops`.
5. LOW / design. `internal/kwinplace/retile.go:304-306, 438, 490`. No retile row seeds `HomeName` or `HomeNumber`, so nothing tests that `lym reed retile` finds a home by name or position after its id is gone, or that `recordRetiled` writes back the name and position. The grep of `retile_test.go` for `HomeName|HomeNumber` found nothing.
6. LOW / design. `internal/kwinplace/places.go:716-721`. The duplicate-name branch of `homeIn` (more than one desktop of the remembered name, so it falls back to position) has no row. `TestPlan` and `TestUpdatePlaces_HomesFollowTheirDesktops` use only unique names (`places_test.go:828-833`).
7. LOW / design. `internal/kwinplace/flow.go:145-146, 201-202`. Nothing tests that the parent deadline is shared across retry attempts: a retry after the parent wait gave up must not wait again. Every retry row (`flow_test.go:773-800`) runs without a parent wait.
8. LOW / design. `internal/kwinplace/watch.go:210-213`. No test covers `Regrid` failing when the placement lock is not free, or its handling of an unsettled window, which keeps its zone after the others.

Tool calls:
1. Grepped the test files for `SpawnWatch`, `watch-window` and `RoleWindowWatch`, for `HomeName` and `CreateDesktops` in the retile and runner tests, and for the lock rows in `flow_test.go`, and listed the test files. The manifest named no tests of these.
2. Grepped the `reedcli` placement-child tests for the `Spawn` and registration checks, to compare `Spawn`'s coverage with `SpawnWatch`'s. The manifest did not include those test files.
