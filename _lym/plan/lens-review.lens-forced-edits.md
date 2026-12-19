```yaml
lens: forced-edits
outcome: reported
```

The plan has one blocking defect, a medium stale-doc gap and four low findings. I checked each card's forced edits: callers, tests that assert what it changes, doc citations, guard lists and glyphs.

**BLOCKING — Card 6 (and the overview's "Platforms" decision, card 9): the pty harness can't move into an untagged rig.**
- Card 6 moves `startInPTY`, `attachGeometryPTY` and `waitForClientAttached` into `realtmux_helper_test.go` with no build constraint. Its stated reason is that "ptykit compiles on every platform".
- The harness itself is not portable. It uses `unix.Winsize` and `unix.IoctlSetWinsize(... unix.TIOCSWINSZ ...)` (`internal/reedengine/attachgeometry_integration_test.go:70-71`) and `syscall.SysProcAttr{Setsid: true, Setctty: true}` (`:80`). Its file is `//go:build linux` today.
- Untagged, the package's test binary stops compiling on Windows, and the pty subtests of cards 9 and 10 would call it on every platform.
- The overview's "Platforms" bullet makes the same claim, so it is false too.
- No card keeps the harness behind a Linux build constraint, for example in a support file of the rig with a `_linux` suffix.

**MEDIUM — the scope's guards and docs: `tools/sandbox/SANDBOX-REED-SUITE.md` cites reedcli tests that card 17 deletes, and no card lists it.**
- `SANDBOX-REED-SUITE.md:254` cites `TestSmokeTeardown/RemoveReapsRemovedPaneChildProcesses`.
- `:275` cites `TestSmokeTeardown/DownReapsPaneChildProcesses` and `TestSmokeTeardown/DownLeavesNoTmuxOnSocket`.
- `:325` cites `TestSmokeAttach/AttachRendersInsideHarnessPane`.
- `:363` and `:364` cite `TestSmokeSessionReconcile/ForeignPaneIsReapedByUpAndNeverAdoptedByAdd`.
- `:388` cites `TestSmokeTeardown/DownInOneWorktreeLeavesSiblingSessionAlive`.
- Card 17 deletes `TestSmokeTeardown`, `TestSmokeAttach` and the rest of `TestSmokeSessionReconcile`. Card 19's grep covers only the package's non-test files and `internal/webstercli/cli_tmux_test.go`, so these lines go stale.
- The fix is to add the doc under card 17's `**Edit:**` and repoint each line to its `TestCLILifecycle_RealTmux` subtest.
- `docs/research/speed/test-time-remeasure-2026-12-06/report.md` and `docs/research/gate/septim-gate-bench.md` also name deleted tests. Those are dated reports, so they are not a forced edit.

**LOW — Card 1: three test files are left holding no test function, and the card doesn't delete them.**
- `windowtarget_test.go`, `windowsize_test.go` and `bindingsplan_oplock_test.go` each hold one `func Test` today (grep count 1).
- Card 1 deletes that test from each, by member glyph only. Each file is left with no test function and with imports to fix.
- Card 11 step 4 cleans up "files left with no test function" much later. Card 1 should list the three file paths under `**Delete:**` in place of their member glyphs.

**LOW — Card 14 and the overview's "The hub release helper" decision: the stated reason is false.**
- The overview says `deferHubRelease` "keeps its hub argument" because "the hub path is what its rename probe needs".
- Every caller I read passes the worktree: `deferHubRelease(t, h.PrimeWorktree())` at `internal/reedcli/smoke_resume_test.go:93`, `:207` and `internal/reedcli/smoke_lifecycle_windows_test.go:34`.
- So it already takes the worktree path that D6 asks for. The decision should say so instead of claiming a hub argument.

**LOW — Card 14: its claim about who still changes the working directory is incomplete.**
- The card says no caller but `TestSmokeClaudeResumeRecallsCodeword` changes the working directory into the hub.
- At card 14's commit, `TestSmokeCrashRecovery` (`smoke_resume_test.go:95`, deleted only in card 16) and `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` (`smoke_lifecycle_windows_test.go:36`, deleted in card 19) also call `t.Chdir`.
- All three call `deferHubRelease` before `t.Chdir`, so the restore runs first and nothing breaks. Only the claim needs correcting.

**LOW — Card 6, and card 14's moved helpers: each card lists the helpers it moves to another file under `**Edit:**`, but says no line of them changes.**
- The rubric's typing rule points to `**Move:**` (or an Edit on the destination plus a Delete at the source) as the label that fits a relocation.

Tool calls I made beyond the context I inherited:
1. `lym quarry resolve` on the card glyphs (the first form printed nothing, so I re-ran it): to confirm each glyph the cards list. Every one resolved as `found`.
2. `lym quarry resolve` on the rest, plus greps of `cli.go`, test-function counts, platform-only symbols and repository citations of the deleted tests: the exploration didn't cover `Command()`'s existence, which files card 1 empties, the harness's `unix`/`syscall` use, or doc citations outside the reed packages.
3. A grep of `SANDBOX-REED-SUITE.md` and the docs trees for reed test names: call 2 flagged the file, and my context didn't hold its lines.
4. A grep of the `deferHubRelease` and `t.Chdir` order in `smoke_resume_test.go` and `smoke_lifecycle_windows_test.go`: to check card 14's claim about cleanup order.
