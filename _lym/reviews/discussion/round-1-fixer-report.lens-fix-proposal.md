```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fixer carried out as proposed (fix-proposal lens).

Fixed as proposed and checked: F1, F2, F3, F4, F5, F6, F8, F10, F11, F12. F7 and F9 were fixed differently, so they are outside this lens.

**MEDIUM. F2, D6 CLI lifecycle: the foreign-pane subtest is folded into a parallel flow on a shared session.**
- Changed text: "a foreign pane that up reaps and add never adopts, its pid polled gone".
- The subtest asserts the session's whole pane set: "len(panes) != 1 || !paneLiveOnSession(panes, selvage)", and later "len(panes) != 2".
- It also depends on the up's reap being authorized only "with zero strands tracked".
- D6 says "A reedcli flow test calls `t.Parallel` and runs its subtests in parallel". Siblings in the same worktree's session add strands (add, naming, `--if-absent`, remove), so both pane-count checks and the zero-strand precondition fail under them.
- D4's sharing rule only bounds the server ("names its own sessions … asserts nothing about the server's whole session set"). It says nothing about a subtest that asserts one session's whole pane set while siblings share that session.
- The same holds for `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp` in Recovery, which asserts "exactly the new Selvage pane … and the record-bound strand panes".
- Evidence: `internal/reedcli/smoke_lifecycle_test.go:96-125` and `:138-181`.
- Missing: such a subtest takes its own worktree, or its own hub, or runs serially.

**MEDIUM. F1, D2: the named tests may not exist, and the Constraints may forbid building them.**
- Changed text: "Each extraction's calls are pinned by a kept tier0 test of D5's per-verb-family set, kept with its call assertions for the verb that runs the decision".
- No `_test.go` file in reedengine names `ensureShellWindowLocked`, `classifyRecordedSessionLocked`, `strandNameLocked` or `pruneWindowGroups`. `strandWindowTargetFor` appears only in the integration tests `bar_integration_test.go` and `bindings_integration_test.go`.
- So "kept" may name tier0 call-sequence tests that do not exist today.
- Building them needs new scripted `fakeTmux` answers. Constraints forbid that: "The cut adds no new hand-scripted tmux answers to it. A kept tier0 test uses only answers the kept tests already script".
- Not verified: whether verb-level `fakeTmux` tests reach these paths without naming the functions. I only searched by name.

**LOW. F10, D5: the Slack toggle is placed in the wrong family.**
- Changed text: "the session reap and Slack toggle go to family 2".
- The Slack toggle's tier2 test is `TestPinnedLines_RealTmuxBootByATestBinaryPinsNone` ("a server booted by this test binary holds no lym line"), which is a server-boot fact and belongs to family 4.
- Its tier0 test `TestShowToggleOutcome` pins "the tmux calls that show a toggle's outcome on the clicking client's bar", which belongs to family 3.
- Neither belongs to family 2, Windows and layout.
- Evidence: `internal/reedengine/slacktoggle_integration_test.go:15-18` and `internal/reedengine/slacktoggle_test.go:49-53`.

**LOW. F11, D5: the reason given for keeping the sole-strand test is contradicted by the test's own comment.**
- Changed text: the sole-strand test stays a contract test "since it pins the sole-strand side of the last-pane fate `doc.go` lists".
- The test's comment says "The empty-session branch of RemoveStrand is therefore not reached here", because Selvage keeps the session alive.
- So it does not pin the last-pane fate `doc.go` lists at `internal/reedengine/doc.go:272`. That is the premise D5's "stays a test of its own" rule needs, so the review's other choice, a family-1 subtest, fits better.
- Evidence: `internal/reedengine/contract_integration_test.go:567-569`.

**LOW. F6, D6 Recovery: "in place of the `pwsh` line" is false on Windows.**
- Changed text: "its strand runs the portable `smokeReapLaunchCmd` line in place of the `pwsh` line".
- On Windows, `smokeReapLaunchCmd` returns that same pwsh line, "pwsh -NoExit -Command Write-Host ready".
- Evidence: `internal/reedcli/smoke_test.go:191-196`.

**LOW. F4/F6, D6 serial-state paragraph: it names state from a test the fix deletes.**
- It lists "`t.Chdir` (`smoke_resume_test.go`)", which is `TestSmokeCrashRecovery`'s `t.Chdir` at `smoke_resume_test.go:95`.
- The same fix deletes `TestSmokeCrashRecovery`, and D6 item 1 now drives the folded subtests through `clihelp.ExecuteIn`. Nothing kept is shown to need that `t.Chdir`, so the paragraph names process-global state that no longer exists.

Tool calls:
1. Grepped reedengine's `_test.go` files for the D2 candidate functions, and listed the slacktoggle tests. My context showed the production callers but not which tests reference them, or what the slacktoggle tests pin.

I created no throwaway repositories.
