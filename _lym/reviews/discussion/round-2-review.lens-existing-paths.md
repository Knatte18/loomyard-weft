```yaml
lens: existing-paths
outcome: reported
```

Task: the existing-paths lens over the round-2 discussion pair. I traced what each decision's changes meet in the running code.

**Paths traced**

D1
- File-length ratchet (`cmd/lym/filelength_test.go:40-43`, judged by `fileLengthFailures`): survives. Only D and E lower entries, and E follows D.
- Files reached by the moves of D5 and D7 that no task owns: breaks, see finding 2.
- Hub-kept cost baselines that parallel landings of B, C, D and F lower: survives. The hub keeps them and the landing sets them (`pattern/PATTERN-test-speed.md:340-342`), so there is no shared tracked file.

D2
- Later-registered cleanups (tmux `KillOnCleanup`, `reed.Down`, watchdog kill): survives. They run before the copy's cleanup.
- `hubforge`'s own teardown and the temp-dir removal: survives. Both are registered before the copy returns, so they run after the cleanup.
- Fixtures that already register the cleanup (`newBadReedUpFixture`, hub events, resume refusal, bootstrap heal, `registerHubServerTeardown`): survives. A second registration finds nothing left.
- Steps that take their own copy in a subtest (`awaitRunOverOwnCopy`, `awaitRecaptureSteps`, `wiringPairHub`): survives. The temp root belongs to each `T`.
- A pusher that verbs start detached in the Bolt directory: survives. Its cwd is under the copy's root, and it is killed at once.
- `tmuxkit`'s `afterRun` leftover check: survives.
- `costkit`'s sleep sampler: survives with the timer-in-select wait.
- The hermetic-env guard's `hubforge.CopyHub` token: survives. The helper file still holds the token.
- The builder call-site scan behind `builderbudget_test.go`: breaks, see finding 1.
- The tier0 purity scan (`cmd/lym/tierpurity_test.go:94-96`): weakened in the same way, see finding 1.

D3, D4
- Goto guards, and the queue hub's use of `parentFixture` from C's files: survives. B and C only cut steps.

D5
- The seams' other readers (`arm.go`, `sharedbootstrap.go`, `darnwiring.go`, `commitrecords.go`, `drivewiring.go`): survives for behaviour.
- The tier0 tests of the moved rules: breaks, see finding 2.

D6
- Writers and readers of the replace trailer (`recordHistory`, the replace verb, the dropped-entry check): survives. D6 admits edits in user files.

D7
- `settledGuard`, the driver-lock probes, `tented.go` and `brokerrun.go`: survives for behaviour.
- The tier0 tests and other users of the moved choices: breaks, see finding 2.

D8
- `gitrepoboundary_test.go`'s pins: survives.

D9
- The detached pusher behind `lym loom pusher`: survives.

D10
- Baseline set, lower and raise paths: survives.
- The builder cap G lowers: holds as a number, but no longer measures hub copies, see finding 1.

D11
- The `norecoverydeny` scan of moved refusal texts: survives. It covers `internal/loom*`.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md#D2` (also D10 and D11)
   - **Summary:** D2's copy helper empties the builder cap that D10 and D11 rely on against erosion, and the record does not say so.
   - **Evidence:**
     - The scan counts call sites, so "a helper many tests call" counts once (`internal/testkit/scankit/buildercalls.go:69`). It counts only calls into `internal/hubforge` and `internal/gitkit` (`:66`).
     - Today every hub copy is a counted `hubforge.Copy*` site. After A, all of them go through one helper, so a new test that copies another hub adds no counted site and passes the cap.
     - `builderbudget_test.go` states the cap's purpose: "so a new hub test extends a family's broad test or goes to a lower tier instead of building hubs of its own".
     - D10 still has G set the cap "to the count its scan then finds", and D11 puts the flow tests "under the builder cap".
     - The tier0 purity scan bans the `hubforge.CopyHub` token per file (`cmd/lym/tierpurity_test.go:95`), so a tier0 file that calls the helper passes it as well.
     - This downgrades a guard with no stated bound, which the rubric's attack-surface rule makes a finding.
   - **Fix:** Choose one of these:
     - Have A count the helper's call sites in the package's builder cap, and name that change and its file in D2.
     - State in D2 and D11 that the cap no longer sees hub copies, and that the cost baseline of `PATTERN-test-speed` is what bounds a new copy.

2. MEDIUM, design, `_lym/discussion/decision-record.md#D1` (also D5 and D7)
   - **Summary:** D1 limits each task to the files its decision names, but D5's and D7's Files omit the existing tier0 tests and users of the rules they move. Those tasks cannot compile, or must leave duplicate rows, within their own lists.
   - **Evidence:**
     - D1 says "Each task B to F changes only the files D3 to D7 name for it". D6 alone adds "the files that use a moved function or constant".
     - D7 moves "the pause and skip verdicts" of `prepush.go`. That rule is `skipsCheck`, whose tier0 test is in `prepush_test.go`, which D7 does not list.
     - D7 also moves the choices of `resume.go`, `start.go` and `parkwait.go`. Their tier0 tests sit in `resume_test.go`, `start_driver_test.go` and `parkwait_test.go`. `noLiveDriverMessage` is also used by `tented.go`, and `driverNotParkedMessage` by `brokerrun.go`. None of these files is listed.
     - D5 has the same gap: `aheadwiring_test.go`, `landingdeps_test.go` and `pawlwiring_test.go` hold the tier0 tests of rules in its four production files.
     - This is a gap in the Files method, not a request for a call-site list. I found no file that two parallel tasks would both edit because of it.
   - **Fix:** Put D6's clause in D1 for every task: a task may also edit the files that use or test a function it moves, for that use alone. Then drop the clause from D6.

**Tool calls**
1. Read `scankit`'s builder-cap scan and the `cmd/lym` guards that match `hubforge` tokens. My context held the cap's caller but not what the scan counts.
2. Searched for where package cost baselines are stored and written. My context did not show whether parallel tasks would edit a shared tracked file.

I created no throwaway repository.
