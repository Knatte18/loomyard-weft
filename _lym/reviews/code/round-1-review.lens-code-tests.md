```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens on the test-only diff to `internal/areacli/area_test.go`.

**Critical behaviours and the tests that pin them:**
- `detachFromPane`: the detached child is out of the pane's session before the pane ends. It is test support, not production behaviour, so its break would land no wrong code and corrupt no record. When the helper breaks, the subtests that wait on the detached process fail. Those subtests are `ARebootedServerLeavesItsProcessesSignallable` (`one(t, "beam dobby", prime)`, area_test.go:949), `APaneBootsAKilledServerAgain` (`eventually` on `.status`, area_test.go:974), `AKilledSupervisorNeedsAStop` (`one(t, "beam dobby", prime)`, area_test.go:1019), `GitInTheAreaTakesTheAreasTokenAlone` (`eventually` on `fill.out`, area_test.go:1103) and `AnotherAreaHubsProcessesGetNoMoreThanDeliveryFromTheDaemon` (`eventually` on `survivor.answers`, area_test.go:1378). They pin it as far as anything can, since the race depends on scheduling.
- Production behaviour: the diff adds or fixes none. No production file changes (`git diff --stat` shows only `internal/areacli/area_test.go`).

**Findings:** none.
- The diff adds no new test and no new subtest. It routes five existing call sites through one helper, so no narrow tests could be merged into a broad one.
- The diff loosens no assertion or limit. `areaWait` and every `eventually` and `one` check are unchanged.
- No test fails red-first on the merge base. The decision record's `Added after Discussion` entry "No test seam" accepts that, and the rubric bars a finding against the answer key.

Tool calls: none.
