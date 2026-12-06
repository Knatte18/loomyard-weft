```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. Two LOW findings.

**1. LOW — `_lym/landing/summary.md:37`, "`TestBoot_TmuxConf` from seven servers to two"**
- F3 restored `ParseErrorBootsAppliesNothingAndWarns`, which boots its own server.
- It also turned `FileEndingTheSessionFailsTheBootAndLeavesNoServer` into two rows, and each row gets its own hub and server.
- `TestBoot_TmuxConf` now holds the main subtest's two servers, two table-row servers and the parse-error server, five in all, so "two" no longer holds.
- The same line's "bindings went from four rigs to one, bar from three to one" still holds, since F3 added steps to the existing rigs only.
- Evidence: the post-fix `tmuxconf_integration_test.go` shows one `tmuxConfEngine` per subtest or row.
- Fix: change "two" to the new count, or drop the figure.

**2. LOW — `_lym/landing/summary.md:21`, "boot-guard candidacy and Down's stop decision"**
- F10 put Down's corrupt-state listing, session kill and state deletion into `TestDown_WritesTheDiscoverStopOnlyWhenItEndsTheServer`.
- Down's listing decisions are therefore pinned at tier0 as well, and the line names only the stop decision.
- This is minor and arguably covered by "Down's stop decision".

Checked and consistent:
- No leftover references to `TestMarkOwnWindowLocked`, `TestDown_ListsEveryWindowsPanesOverACorruptState`, the two old join test names or the old `TestSmokeLifecycle` subtest names in code or tracked docs outside historical reports. The `TestSmokeLifecycle` mentions that remain in `docs/` are measurement reports and `summary.md:42`, which says `TestSmokeLifecycle` became `TestSmokeSessionReconcile` and `TestSmokeAttach`.
- `summary.md:26` still says tier2 covers "split direction and the resize hook". That holds, since the test moved to `sharedwindowresize_integration_test.go`.
- `summary.md` makes no claim about the teardown cycle count or the 500 ms window, so the F5 revert leaves nothing stale.
- `ownwindow_test.go` header and `ownwindow_integration_test.go` header agree with the moved and merged tests.
- The `TestProbeCapabilityLocked_RunsVersionThenListCommandsThroughTmuxCmd` kept in place agrees with the tier0 count of 209 in `summary.md`.

Tool calls:
1. Bash grep for removed or renamed test names and file references across `.go` and `.md` files, plus a grep of `summary.md` for stale claims, because my context held no repo-wide search.
2. Read `_lym/landing/summary.md` lines 1-40, because my context held only lines 40-79 of it.

No throwaway repositories created.
