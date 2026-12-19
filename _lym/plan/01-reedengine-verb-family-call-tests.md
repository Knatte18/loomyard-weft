# Card 1 — reedengine-verb-family-call-tests

**Create:**
- `internal/reedengine/verbfamilies_test.go`
- `plan:internal/reedengine#TestStrandVerbs_TmuxCalls` -> `func TestStrandVerbs_TmuxCalls(t *testing.T)`
- `plan:internal/reedengine#TestWindowVerbs_TmuxCalls` -> `func TestWindowVerbs_TmuxCalls(t *testing.T)`
- `plan:internal/reedengine#TestClientVerbs_TmuxCalls` -> `func TestClientVerbs_TmuxCalls(t *testing.T)`
- `plan:internal/reedengine#TestServerVerbs_TmuxCalls` -> `func TestServerVerbs_TmuxCalls(t *testing.T)`

**Delete:**
- `internal/reedengine#TestPasteSubmit`
- `internal/reedengine#TestEnsureShellWindow`
- `internal/reedengine#TestPinGeometryOptionsLocked`
- `internal/reedengine/bindingsplan_oplock_test.go`
- `internal/reedengine#TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession`
- `internal/reedengine/windowtarget_test.go`

**Uses:**
- `internal/reedengine#fakeTmux`
- `internal/reedengine#newTestEngine`
- `internal/reedengine#installIfAbsentTmux`
- `internal/reedengine#answerGenerations`
- `internal/reedengine#countLogLines`

**Intent:**
D5's tier0 per-verb-family tests, one per family, in the new file `internal/reedengine/verbfamilies_test.go`, which is tier0.
They exist before any D2 extraction (cards 2 to 4), so each extraction's tmux calls are pinned by a test that passes unchanged across it (D2).
Each test drives its verbs through `fakeTmux` and asserts the tmux calls in order with `Sequence`, `ArgvFor` or `Calls`.
Each test is built only from answers the absorbed tests already script, or the fake's default empty answer to an unscripted verb:
no new hand-scripted tmux answer is added (`PATTERN-test-stand-ins`, the record's Constraints).

- `TestStrandVerbs_TmuxCalls` (family 1) takes in `TestPasteSubmit` whole, as its paste-submit subtest:
  its single `load-buffer`, its `delete-buffer` on a failed load, its stdin and its buffer-name prefix.
  It calls `t.Parallel`.
- `TestWindowVerbs_TmuxCalls` (family 2) takes in `TestEnsureShellWindow` and `TestPinGeometryOptionsLocked` as subtests.
  It captures the process-wide logger through `logcapture.CaptureVerbose`, so it runs serially and says so in its doc comment (D5).
  - The shell-window subtest keeps every case and assertion of `TestEnsureShellWindow`,
    and gains one ordered assertion per case of the calls `ensureShellWindowLocked` makes, read from `fake.Calls()` filtered by argv:
    the `list-panes -s` carrying `sessionPaneWindowFormat`, the `list-windows` carrying `sessionWindowFormat`, `rename-window`, `move-window`,
    and the `set-option` calls carrying `automatic-rename` or `shellCheckFailedOption`.
    The filter leaves out the geometry pins `AttachArgv` runs and the own-window placement `OpenWindow` runs, so each case's literal is that function's calls alone.
  - The geometry subtest keeps every subtest of `TestPinGeometryOptionsLocked`;
    its `AllOptionsIssued` and `ShellPinsFollowTheOptionPins` already pin the order of `shellOptionArgvs` and `statusFormatPinArgvs` calls.
  - A window-target subtest drives `AddStrand` on an engine whose saved state records `SelvagePaneID: "%9"` and no `PaneGeneration` stamp,
    so the generation adoption keeps the binding, and whose `installIfAbsentTmux` listing lacks `%9`.
    It asserts, read from `fake.Calls()`, an adjacent pair: a `list-panes -s` carrying `sessionPaneWindowFormat` followed at once by a `list-windows` carrying `strandsMarkerFormat`.
    The marker format is read only by the target choice, so the pair isolates it from the other `list-panes -s` readers on the add's path.
    The fake derives the `@0` session listing from the `list-panes` answer and answers the marker listing empty,
    so the choice falls back to the session's current window, as `faketmux_test.go`'s `fakeStrandWindow` doc says.
    The subtest asserts only that adjacent pair and ignores `AddStrand`'s error:
    the Selvage rebuild after the pair has no scripted answer, and the no-new-answers rule adds none,
    so the subtest depends on neither outcome of the add.
    It also takes in the nil-state row of `TestStrandWindowTarget_NilStateIsTheCurrentWindowWithoutARoundTrip`: no call at all.
- `TestClientVerbs_TmuxCalls` (family 3) takes in `TestWithOpLock_RepinsBindingsBeforeTheStepOnlyForAStaleStamp` whole:
  the status-format pins, then the build-stamp write, then the first `bind-key`.
  It calls `t.Parallel`.
- `TestServerVerbs_TmuxCalls` (family 4) takes in `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession`,
  keeps its refusal assertion,
  and gains an assertion that `fake.Sequence("display-message", "list-sessions")` is
  `display-message`, `list-sessions`, `display-message`: the live probe, then the classification's listing and its probe.
  `answerGenerations` already scripts those reads.
  It calls `t.Parallel`.

The deleted tests' bodies move into the subtests, so no case is lost.
`bindingsplan_oplock_test.go` and `windowtarget_test.go` each hold only the test moved out of them, so both files are deleted.
`windowsize_test.go` keeps `bindKeyArgvCount` and `wantButtonRowArgv`, which `buttonrow_test.go` calls, and stays as a support file.
The plan tier0 budget: the four tests replace six whose runtime they carry; they add about 0.5 seconds to one tier0 run.

**ImpactSummary:** test-only; six tier0 tests in five reedengine test files fold into one new tier0 file, no production code changes.

**Commit:** 1: reedengine: pin each verb family's tmux calls in one tier0 test
