```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checking that every step, row and test the fix added can be carried out from the state it names, and leads somewhere.

Steps and tests checked:
- D2's per-extraction sequence tests (families 1–4).
- D5's added add-after-removal step in `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`.
- D5's placement rule for tier2 tests on no family's list.
- D6's lifecycle subtests: foreign pane, rewrite refusal, `--if-absent`, anchor, detached remove from inside a strand.
- D6's non-chdir release helper.
- D6's recovery subtests: scrubbed `reed.json`, and resume after the server is killed.
- D6's serial process-global test.
- D4's shared-server rule for options and bindings.
- D8's stamped before row.

Findings:

1. LOW. In D6 item 1, the sentence "a foreign pane that up reaps and add never adopts, its pid polled gone" moves `ForeignPaneIsReapedByUpAndNeverAdoptedByAdd` into the CLI lifecycle flow, but the record never says which session that subtest runs on.
   - The step can't be carried out as the record now states it if the subtest shares a session.
   - D6 says the flow "calls `t.Parallel` and runs its subtests in parallel".
   - The subtest asserts the session's whole pane list: "leaving exactly Selvage", then exactly the strand's pane and Selvage (`internal/reedcli/smoke_lifecycle_test.go:96-125`). It held only because `TestSmokeSessionReconcile` ran its steps in order on one session (`:60-64`).
   - On the lifecycle hub's prime session, any sibling subtest that adds a strand in parallel breaks that count.
   - D4's sharing bound covers only the server's whole session set or client set, not one session's pane set. So nothing in the changed text sends this subtest to its own worktree session.
   - The same holds for the scrubbed-state subtest, which asserts "exactly the new Selvage and the strand panes" (`:159-171`). It sits in the recovery flow, whose subtests are also parallel.
   - Way forward: state that each of these subtests boots its own worktree, and so its own session, or runs in the flow's serial test.

Checked and sound:
- **D2 sequence tests:** a tier0 fake stand-in for tmux exists for the files involved (`installFakeTmux` in `windoworder_test.go`, `windowtarget_test.go`, `windowsize_test.go`), and `generation_test.go`, `ownwindow_test.go` and `strand_test.go` use `fakeTmux`. So the D2 sequence tests can be built from answers already scripted.
- **Release helper and `t.Chdir`:** in the recovery serial test, `t.Chdir` is registered after the release cleanup. It runs first and restores the working directory, so a release helper with no chdir still works.

Tool calls beyond context:
- Listed the D2 candidate files' tier0 and integration test files and which of them use `fakeTmux`, to check that the per-verb-family sequence tests can be built without new scripted answers.
- Grepped `windoworder_test.go`, `windowtarget_test.go` and `windowsize_test.go` for their tmux stand-in and call assertions, since my context did not show how those tests drive tmux.

I created no throwaway repositories.
