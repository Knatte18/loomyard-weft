```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked every pair of decisions that act on the same state, file, command or invariant, then held each acceptance criterion and constraint against the decisions it touches. Six findings, three of them MEDIUM.

**Pairs checked**
1. D6 tier0 "existing tables … stay" against D7 deleting the rule cases of `TestRemoveDetach` and `TestStatus_ReportsRetiringPerStrand`, and D4 folding `fakeStrandOps`: broken (F2).
2. D6's one tier1 window flow against D5's serial rule for process-global state: broken (F3).
3. D6's recovery flow taking in `TestSmokeCrashRecovery` against D4's rule on when a recovery subtest registers its key: broken (F4).
4. D6 "when it needs no LLM" against the criteria on reedcli's tests and on which test functions remain: broken (F4).
5. D2 plus the criterion that `tmuxrec`'s replay shows the call sequences are unchanged, against D5 and D7 deleting the tier0 `fakeTmux` tests: broken (F5).
6. D4's rule for sharing one server against D5 family 3 (bindings, mouse and tmux.conf boot) and family 4 (server config pins): broken (F6).
7. D5's serial test against D4's register-after-first-boot rule, for the `reed.tmux_conf` and `HOME` tests: held.
8. D7 deleting `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` against D5 keeping the sole-strand removal as a subtest, and D5 keeping each `doc.go` wire-contract test under its own name: ambiguous (F7, LOW).
9. D6 keeping the CLI flow at `cli_integration_test.go` against the `cwdmutation` constraint and its `clihelp.ExecuteIn` seam: held for the kept file. The tests that fold in still use `t.Chdir` (`smoke_resume_test.go:95`); the record names no file for the recovery flow, so nothing breaks yet.
10. D6's recovery case "stale state file" against D7 deleting all of `TestSmokeSessionReconcile`, which includes the scrubbed-`reed.json` wedge: broken (F8, LOW).
11. D3's tier1 flow against D4's hub start and the constraint that a tier1 support file registers no tmux key: held. The tier1 files use `CopyHub` and `lymbin` only.
12. D1 putting functions in their own package against the `PATTERN-file-length` ratchet on `lifecycle.go`: held.
13. D2 and D3 against `PATTERN-test-only-code`: held.
14. D7 deleting unused `fakeTmux` helpers against the `PATTERN-test-stand-ins` constraint: held.
15. Scope keeping the `render` tests, and D7 keeping the enforcement tests, against the criterion listing the only test functions left: broken (F1).
16. D8's `latest` before figures against the criterion that each figure matches its run's own `tier_runs` entry: weak (F9, LOW).

**Findings**

- **F1. MEDIUM, consistency.** `decision-record.md`, Acceptance criteria, the "test functions after the cut are only these" bullet. That list leaves out several tests other decisions keep:
  - the `render` tier0 tests, which Scope leaves unchanged;
  - `panebin_enforcement_test.go` and `selvagepane_enforcement_test.go`, which D7 says stay;
  - reedengine's existing tier0 tables of pure `plan*`/`parse*`/`classify*` functions, which D1 relies on and which are not D2 or D3 tables;
  - the tier0 tests of the other reedengine files, such as `tmuxfloor`, `proctree` and `socketfile`.

  Read literally, the criterion requires deleting what D1, D7 and Scope keep. Evidence: decision-record.md:16, :167-168, :36 and :239. Fix: list the kept categories in the criterion, or limit it to the tier1 and tier2 test functions.

- **F2. MEDIUM, design.** D6's tier0 bullet against D7's second ground and D4's list of rigs to fold.
  - D6 keeps "the existing tables", but D7 deletes "the rule cases of `TestRemoveDetach` and `TestStatus_ReportsRetiringPerStrand`, which reedengine tests".
  - Both are tier0 reedcli tests over `fakeStrandOps`. The rules they pin belong to reedcli, not reedengine: mark retiring before spawning, clear the mark when the spawn fails, and name a failed clear in the error. The spawn is reedcli's own `c.spawnRemove`.
  - Once D4's rig fold takes `fakeStrandOps` away, nothing covers those rules. D6's tier2 "remove detached" covers only the happy path.

  Evidence: removedetach_test.go:59-63, :81-98, :183-212; decision-record.md:86, :134, :146. Fix: keep `TestRemoveDetach` as reedcli's tier0 table and drop it from D7's list.

- **F3. MEDIUM, design.** D6's tier1 flow against D5's serial rule.
  - D6 folds the OOM file and the end-pair-processes file into one tier1 flow, and states no rule for process-global state.
  - The OOM test calls `t.Setenv(agentname.StrandNameEnv, "")`. `TestEndPairProcesses` installs a process-global `pauserecord.InstallGate`. Both are serial on purpose.
  - D5's "one serial test per family that names the state" covers reedengine only, so a parallel tier1 flow would race those globals.

  Evidence: oomnotice_integration_test.go:85-88; endpairprocesses_integration_test.go:23-25, :35; decision-record.md:107-108, :132-133. Fix: apply D5's serial rule to the reedcli flows too, naming those two states.

- **F4. MEDIUM, design.** D6's recovery flow and tier3 bullet against D4 and the criteria.
  - `TestSmokeCrashRecovery` already needs no LLM: it imports no `llmkit`, and its strand runs `pwsh -NoExit -Command Write-Host ready`. The "when it needs no LLM" condition leaves to Plan a fact that is already settled, and its other branch would leave a second tier3 test. The criteria allow one, "the kept tier3 test".
  - The test registers the hub's key before its first `up` and later kills the server. D4 says a subtest that asserts recovery after a kill registers its key after reed's first boot, so the test cannot fold in as written.
  - Its launch line needs a `pwsh` binary that tier2 hosts are not shown to have.

  Evidence: smoke_resume_test.go:88-106, :146; decision-record.md:91, :129, :233. Fix: state that it needs no LLM, fold it at tier2 with its key registered after the first boot and a launch line that needs no `pwsh`, and drop the condition.

- **F5. MEDIUM, design.** D2's "same reads in the same order" against D5 and D7 deleting tests, and the criterion naming `tmuxrec` as the proof.
  - `tmuxrec`'s scenarios reach only the session start, status, the server pane listing and paste-submit, through shuttle's runner and `reedengine.NewOver`.
  - They reach none of D2's other extractions: the shell-window fix, `pruneWindowGroups`, the strand-window target, the generation classification across a server rebirth, the name reclaim and the window-size argv.
  - D5 keeps a tier0 `fakeTmux` sequence test only "such as paste-submit's" and deletes the rest. Once those deletions land, nothing shows the other verbs' sequences are unchanged.

  Evidence: tmuxrec/scenarios_test.go:38-60, :106-185; testdata has four recordings; decision-record.md:44-51, :115-116, :231. Fix: name, for each D2 extraction, the kept tier0 sequence test or tier2 subtest that pins its calls, or narrow the criterion to what `tmuxrec` reaches.

- **F6. MEDIUM, design.** D4's rule for sharing a server against D5 families 3 and 4.
  - A subtest that sets server-wide options or global key bindings names its own sessions, kills no server and asserts nothing about the whole session set, so D4 lets it take the shared server.
  - Those writes are server-wide: server config pins, the mouse and tmux.conf boot, and bindings. They change what sibling subtests on that server read.
  - D4's exceptions cover only clients, `down`/`kill-server` and reed's own start, logs and recovery.

  Evidence: decision-record.md:88-91, :104-105. Fix: add an exception that a subtest which writes or asserts server options, hooks or global bindings takes its own key.

- **F7. LOW, consistency.** D5 says the sole-strand removal "now in `contract_integration_test.go` is a kept subtest here", folding it into family 1. The same decision also keeps each contract test that pins a `doc.go` wire behaviour as a test of its own. `doc.go` lists the last-pane fate and `RemoveStrand`'s re-probe, which `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds` pins. The two statements disagree on whether it stays a test of its own; D7's deletion is safe either way. Evidence: reedengine/doc.go:276-278; contract_integration_test.go:565-570; decision-record.md:102, :110-112. Fix: say which applies.

- **F8. LOW, design.** D6 keeps "a stale state file whose strand the CLI restores" (`TestSmokeStaleStateFile`). D7 deletes all of `TestSmokeSessionReconcile` as rechecking reedengine rules. That test includes `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp`, a past fault (the "no space for new pane" wedge), and no reedengine test found removes `reed.json` while the session is up. The two decisions keep one state-loss case and drop the other without saying why. Evidence: smoke_lifecycle_test.go:127-181; grep for a state-file removal in the reedengine integration tests found none. Fix: place the scrub case in D6's recovery flow, or name the reedengine test that covers it.

- **F9. LOW, consistency.** D8 ties the after figures to a `tier_runs` entry, but the before figures are a `latest` value that later runs keep replacing. reedcli's tier2 `processes` reads 1035 now, against the record's 1036 (measured 15:29 on septim). The before row names no `measured` time or host, so the criterion's match cannot be checked for it. Evidence: `lym gate report` `package_costs`; decision-record.md:180-191, :240. Fix: record each before figure's `measured` time and host.

**Tool calls**
- grep for `t.Chdir` and `ExecuteIn` across the reedcli test files: my context did not show which tests that would fold into `cli_integration_test.go` change the working directory.

I created no throwaway repositories.
