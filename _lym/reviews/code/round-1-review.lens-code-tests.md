```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which test would catch a break in each critical behaviour the diff adds, and looked for narrow tests that a broad one could hold.

**Critical behaviours and the test that pins each:**
1. `NarrowsToPair`: which strand names narrow, the hub-wide roles with their numbered forms, and refusing a name that does not parse. Pinned by `TestSessionDomain`'s narrows rows and its `UnparsableName_` subtests (`internal/areaengine/session_test.go:457-490`).
2. `SessionRuleset`: drops only the hub-root grant, keeps every other area rule, grants the pair, Bolt and git directories with duplicates removed, adds farm connect and the lym directory. Pinned by `RulesetGrantsThePairInPlaceOfTheHub`, an exact `cmp.Diff` against literal rights (`session_test.go:521-541`).
3. `SessionRuleset` refuses an area ruleset with no hub-root rule. Pinned by `RulesetWithNoHubRootRuleIsRefused` (`session_test.go:559-565`).
4. `SessionLaunchLine` quotes the provider line and leaves an empty line or an exit line alone. Pinned by the lines table with a literal expected value that holds an embedded quote (`session_test.go:567-584`).
5. `Narrow` nests a domain and the sibling worktree becomes unreadable. Pinned by `TestNarrowKeepsOnlyTheSessionsFolders` (`internal/areaengine/restrict_linux_test.go:262-289`).
6. Outside an area, `runSession` runs the line unchanged and passes its exit code through. Pinned by `TestRunSessionOutsideAnAreaRunsTheLineAsItIs` (`internal/areacli/session_test.go:224-244`).
7. Inside an area, every shuttle launch path wraps its provider lines (`inAreaSession` in `run.go`, `relaunch.go`, `accountrelaunch.go`, `open.go`). **None.**
8. Inside an area, the verb narrows before the line runs, and a failed step (strand name, `sessionPlaces`, the supervisor's `rules` verb, `SessionRuleset`, `Narrow`) runs no line. **None.**
9. The supervisor's `rules` verb answers the area's ruleset. **None.** It fails closed on its own, since an empty answer makes `SessionRuleset` refuse, so I file no finding for it alone; it belongs with item 8.
10. The `hostexits` refactor to `callFromInside` changes no behaviour, so no new test is needed.

**Findings:**

- **MEDIUM**, design, `internal/shuttleengine/areasession.go:15`
  - Summary: no test catches a launch path that stops wrapping its provider lines inside an area. A task session started through that path would silently keep the hub-wide domain, which is the guard this task exists to add.
  - Evidence: the only test that refers to the wrapping helpers is `internal/areaengine/session_test.go`, which tests `SessionLaunchLine` as a pure composer. Nothing calls `inAreaSession` or pins that `Runner.launch` (`run.go:729`), `relaunchForReprompt` (`relaunch.go:66`), `relaunchUnderAccount` (`accountrelaunch.go:267`) and `Open` (`open.go:147`) each wrap. The search for `inAreaSession|SessionLaunchLine` across `*_test.go` found only `session_test.go`.
  - Fix: pin the wrap in the shuttleengine launch-path flow test, through a seam for the inside test. Alternatively, add a pane subtest to the real-area `TestArea` that reads a launched task strand's stored line.

- **MEDIUM**, design, `internal/areacli/session.go:111`
  - Summary: the inside-area path of `lym area session` has no test. This covers gathering `sessionPlaces`, the supervisor's `rules` answer, the narrowing, and the rule that a failed step runs no line (`narrowSession` returns before `cmd.Start`). A break there would start a task session wider than its role allows. The change description admits no session ran inside a live area.
  - Evidence: `session_test.go:3` covers only the outside path. `TestArea` (`internal/areacli/area_test.go:553`, tier 2) boots a real area and already drives commands in panes (`rig.pane`), but has no session subtest.
  - Fix: add a subtest to `TestArea`. It runs `lym area session --command` in a task worktree's pane with `LYM_STRAND_NAME` set, then checks two things: a read of a sibling worktree gets EACCES, and with an unparsable strand name the line never runs.

- **LOW**, consistency, `internal/areaengine/restrict_linux_test.go:262`
  - Summary: `TestNarrowKeepsOnlyTheSessionsFolders` is a new top-level test that the existing `TestRestrictLeavesNoInheritedDescriptorWritable` could hold as a subtest.
  - Evidence: `restrict_linux_test.go:135-150`. Both are tier 1, both skip on the same Landlock ABI check, and both run a child body of the test binary through `childBodies`.
  - Fix: merge them into one restriction test with a subtest each.

- **LOW**, consistency, `internal/areacli/session_test.go:224`
  - Summary: `TestRunSessionOutsideAnAreaRunsTheLineAsItIs` is a new top-level tier-1 test in a package whose broad tier-1 test, `TestAreaCLI`, could hold it as subtests.
  - Evidence: `internal/areacli/cli_test.go:166-171`. `TestAreaCLI` is tier 1 and already skips off Linux.
  - Fix: move the two rows into `TestAreaCLI`.

- **LOW**, consistency, `internal/areaengine/session_test.go:543`
  - Summary: `LymOutsideHubAndNoFarmDirectoryGetNoRule` checks only that two paths are absent, where the sibling subtest compares the whole ruleset exactly. It could be a second row of that exact-comparison subtest, given as a places and expected-rules table.
  - Evidence: `session_test.go:552-556` loops for `/opt/lym/bin` or an empty path. `session_test.go:538` uses `cmp.Diff` against a literal want.
  - Fix: turn `RulesetGrantsThePairInPlaceOfTheHub` into a table of places and expected rules, and make this case a row with its exact expected ruleset.

I created no throwaway repository.

Tool calls:
1. Listed the `Test` functions in the areaengine and areacli test files, the tests that call `Self()`, and the tests that refer to `inAreaSession` or `SessionLaunchLine`. My context held no inventory of the existing tests to find covering or merge-target tests.
2. Read the opening lines of `TestAreaCLI`, `TestArea` and its inside-test subtest, and `TestRestrictLeavesNoInheritedDescriptorWritable`. My context lacked these broad tests' tiers and skip guards, which decide whether they can host the new cases.
