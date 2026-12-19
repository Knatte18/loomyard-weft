---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The serial-test paragraph names the strand-name env, PATH, the run-process env and the pause gate as proposed, but not t.Chdir. The one t.Chdir that moves into a flow is TestSmokeCrashRecovery's (internal/reedcli/smoke_resume_test.go:95); the F6 fix makes its resume subtest drive reed through clihelp.ExecuteIn instead, so no kept subtest carries that state."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed rule gives every subtest that sets a -g or -s option or binds a key its own key. Reed's own boot does all of that on every up: bind-key -n (internal/reedengine/bindings.go:179-189), set-option -g remain-on-exit and mouse (lifecycle.go:512,518), -g status-format and status style (windowsize.go:60-64), -g bar and bindings options (barstate.go:76, bindings.go:224,259), and -s exit-unattached and the tmux.conf claim (tmuxconf.go:84-90). So the proposed rule would stop every reed subtest from sharing a server. D4 now pins the scope fact, lists what reed's boot writes, has the subtests on one shared server boot reed with one config, and gives its own key to any subtest that sets such state to a value of its own, or asserts one."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The bullet is rewritten as proposed, except that 'the existing tier0 tables D1 names' becomes 'the existing tier0 tables of pure functions, such as the plan, parse and classify tables D1 names'. Tables D1 does not name, such as TestNewReapPolicy_ThreeQuestionsAssertedIndependently (internal/reedengine/selvagepane_test.go:61), would otherwise still be read as deleted, which is the gap the finding names."
  - id: F10
    disposition: fixed-differently
    reason: "The placement rule is added, but the Slack toggle goes to family 4 and not family 2, as the self-check found. Its tier2 test, TestPinnedLines_RealTmuxBootByATestBinaryPinsNone (internal/reedengine/slacktoggle_integration_test.go:15-18), pins a fact about the server boot."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

# Round 1 fixer-report: discussion

## Changes

All the edits are in `_lym/discussion/decision-record.md`, unless noted otherwise.

- **F1**:
  - D2 now names, for each extraction, the D5 per-verb-family tier0 test that pins its tmux calls.
    That test is built only from answers today's `fakeTmux` tests already script, and it passes unchanged across the extraction.
  - D2's rationale now limits the `tmuxrec` replays to the path they reach.
  - D5 now has the per-verb-family test assert the calls of every verb whose decision D2 extracts.
  - The acceptance criterion now names the per-extraction tests, and limits the `tmuxrec` clause to session start, stop, paste and status.
  - Open risks now states that the existing answers may not reach the generation and name-reclaim reads.
- **F2**:
  - D7 no longer deletes `TestSmokeSessionReconcile` as a re-check.
  - D6 Recovery gains the scrubbed-`reed.json` case, and D7's critical list gains the wedge.
  - The other four subtests fold into the CLI lifecycle flow, and D6's list now names the `--if-absent` reopen and the told anchor.
  - The foreign-pane pid check stays in that flow. I read both engine tests the finding named as candidates, and neither asserts the pid:
    `spawn_integration_test.go:36` asserts the kill-pane call and that the pane is gone, and `selvagepane_test.go:61` is a policy table.
- **F3**:
  - D7 no longer deletes `TestRemoveDetach`.
  - D6's tier0 bullet keeps it, with `fakeStrandOps`.
  - D4 folds `fakeStrandOps` into the rig, since `down_test.go` also uses it.
- **F4**:
  - D6 gains the serial process-global paragraph.
  - The reedcli acceptance criterion names the serial tests.
  - This one is fixed differently: see its disposition.
- **F5**:
  - D6 item 1 and the Constraints cwd bullet now require every folded subtest to use `clihelp.ExecuteIn` and to change no working directory.
  - The rig's hub release helper never calls `os.Chdir`.
  - Recovery sits in another file.
  - An acceptance bullet is added.
  - The Constraints bullet also now calls the cwd guard's entry a subject-set entry, which is what `cmd/lym/cwdmutation_test.go:28-34` shows it is.
    The record called it an allowlist entry, but the allowlist is empty.
- **F6**:
  - D6 Recovery settles `TestSmokeCrashRecovery`:
    - it needs no LLM, since it holds no `llmkit` call;
    - its claim becomes the resume-after-kill subtest, which registers the key after the first up and drives reed through `clihelp.ExecuteIn`;
    - the subtest's strand runs `smokeReapLaunchCmd`, which picks the launch line per OS;
    - the test is then deleted.
  - The unverified fact holds: `smokeReapLaunchCmd` runs `sleep 300` on POSIX (`internal/reedcli/smoke_test.go:191-196`), and the kept tests already assert panes running it live.
  - In `support-log.md`, Turn 2 item 5 and the question ledger drop "when it needs no LLM".
- **F7**: fixed differently, as its disposition says.
  The finding's unverified fact is settled from the `set-option` and `bind-key` sites listed there.
- **F8**:
  - D7's definition now uses the test-economy rule's wording, and reads run state to include another worktree's session.
  - The critical list gains the scrubbed-state wedge and the rewrite refusal.
  - The rewrite refusal is kept as a CLI lifecycle subtest that reads the socket's session list, and D7 no longer deletes `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite`.
- **F9**: fixed differently, as its disposition says.
- **F10**: fixed differently, as its disposition says.
- **F11**:
  - `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds` becomes a family-1 subtest.
    It pins no last-pane fate that `doc.go` lists, since Selvage keeps the session alive (`contract_integration_test.go:567-569`).
  - The subtest gains a step that adds a strand after the removal and asserts it live.
  - D7's cover for `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` now cites that step.
- **F12**:
  - D8's before table gains a measured stamp and host for each tier.
  - reedcli's tier2 processes is corrected to 1035, read from `lym gate report`'s `package_costs`.
  - The after proof drops "on the same host", and the after figures name their host.

The changes are to design text only, so no test was added or changed, and none was red-checked.

## Self-check

Each fork returned a report.

- fix-claims, LOW: D2 put `shellOptionArgvs` on the server config pins, but its only caller is the window-geometry pinning. Fixed: it moves to family 2.
- fix-claims, LOW: D2 left out `statusFormatPinArgvs`'s geometry-pinning caller. Fixed: family 2 is named too.
- fix-consistency, MEDIUM, merged with fix-proposal LOW (F4/F6): the serial paragraph named a `t.Chdir` that no kept subtest is said to carry. Fixed: the resume subtest drives reed through `clihelp.ExecuteIn`, and `t.Chdir` is dropped from the paragraph.
- fix-consistency, LOW: D7 gave the retiring-status deletion a kept-flow reason under the lower-package bullet. Fixed: it moves under the kept-flow bullet.
- fix-consistency, LOW: the support log's Turn 3 lines read as current. Fixed: a Round 1 entry under Review rounds says which two lines are superseded.
- fix-way-forward, LOW, merged with fix-proposal MEDIUM (F2): the foreign-pane and scrubbed-state subtests assert one session's whole pane set inside parallel flows. Fixed: a D4 bullet gives such a subtest its own worktree, and D6 says so for both.
- fix-proposal, MEDIUM (F1): the per-family sequence tests may not exist, and new scripted answers are barred. Fixed:
  - D2 builds them only from answers today's tier0 `fakeTmux` tests already script.
  - Open risks names the two reads those answers may not reach. `generation_test.go` asserts no calls today.
- fix-proposal, LOW (F10): the Slack toggle was put in the wrong family. Fixed: it goes to family 4.
- fix-proposal, LOW (F11): keeping the sole-strand test as a contract test rested on a false reason. Fixed: it becomes a family-1 subtest, the review's other option.
- fix-proposal, LOW (F6): "in place of the `pwsh` line" is false on Windows. Fixed: the text now says that `smokeReapLaunchCmd` picks the line per OS, in place of the hard-coded one.

No fork reported creating a throwaway repository, and `.scratch` is empty.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round.
