```yaml
lens: walkthrough
outcome: reported
```

Task: walkthrough lens over the round 2 record, one concrete case run end to end per decision.

**Cases walked**

- **D1**: after A lands, D moves the recheck-line rule and F moves the skip and start verdicts, each inside its own Files line. Purpose missed: WT1, and WT2 for the order.
- **D2**: an await hub copy whose verb leaves a board pusher.
  - The helper copies into `t.TempDir()` and registers the cleanup on the same T, so it runs before the hub's removal. The pusher's cwd is under that root and it is killed at once.
  - On tier2 hubs the helper's cleanup is registered before the tmux and driver kills, so it runs after them.
  - The timer wait goes uncounted. Purpose met.
- **D3**: the lone-run flow over one shared queue hub. Each kept flow runs on its own copy, and a step that alone asserts a rule gets a landingshed row. Purpose met.
- **D4**: `TwoLandingsAreHeldWhileOriginIsUnreachable…` pushes both landings and their done writes over a real origin. The dropped cases have rows in `TestDecideParentPush` and `TestHoldWholeParentPush`. Purpose met.
- **D5**: `statusCommitPathspec`'s existence reads become facts for a stdlib-only core function. `RecordAheadAlignEntries` can be entered through `dependencyAwaitDeps`. The mechanism works; the Files line fails (WT1).
- **D6**: "approve and seed row tables" moved by E. Purpose missed: WT3. The trailer reading converts to plain facts and works.
- **D7**: `parkWaiter.mayWait` and `skipsCheck` moved by F. The mechanism works; the Files line fails (WT1).
- **D8**: `oldestHeldRecords` still reads through `IsAncestor` as a git process. Purpose met.
- **D9**: a landing seam entered through `landingDeps`, and a pusher guard through `pusherVerbDeps`. Purpose met; one bound detail is wrong (WT4).
- **D10**: family bars plus the other and lint tests sum to about 11,670. G closes the gap to 10,000. Tier2 is 10,000 + 2,643 calls and 10,000 + 2,681 processes, both under the bars. Baselines are kept by the hub, not in a tracked file, so parallel landings do not collide. Purpose met.
- **D11**: the goto guards and D9's entries agree with the background text. Purpose met.

**Findings**

**WT1 — MEDIUM, design, `_lym/discussion/decision-record.md#D1`**
- Summary: D1 says each task B to F "changes only the files D3 to D7 name for it", but D5's and D7's Files omit the files that call or test the functions they move. D and F cannot both move a rule and keep D1. D6 carries the needed clause ("the files that use a moved function or constant … for that use alone"); D5 and D7 do not.
- Evidence, D5:
  - `pawlRecheckLines` (`pawlwiring.go:460`) and `beamUpWarningLine` (`:361`) are tested in `pawlwiring_test.go`.
  - `rowEntry` (`landingdeps.go:726`) is used by `circling.go` and `landingdeps_test.go`.
  - `reportOfRun` (`landingdeps.go:1141`) is used by `ownercheck.go` and `landingdeps_test.go`.
- Evidence, D7:
  - `skipsCheck` (`prepush.go`) is tested in `prepush_test.go`.
  - `parkWaiter` (`parkwait.go`) is tested in `parkwait_test.go`.
  - `runHaltedAtHandBack` and `driverNotParkedMessage` (`start.go`) are used by `brokerrun.go`.
  - `mustUseLLMDriverArm` (`start.go`) and `noLiveDriverMessage` (`resume.go`) are used by `tented.go`.
- Fix: give D5 and D7 the same clause as D6, the tier0 test files of a moved rule included.
- Severity note: I found no case where two parallel tasks must edit the same omitted file, so this is not BLOCKING.

**WT2 — MEDIUM, consistency, `_lym/discussion/decision-record.md#D1`**
- Summary: the table still gives A `depends_on` "none", and the added entries disagree on the edge. The arbiter's entry puts it on A alone, with no further edge for B to G. The later parent entry puts both tasks on D, E and F and says "D1's depends_on column says so", which it does not. Filed from the table as it stands, A runs beside `autonomy-two-levels`, and both edit `wiringfamily_autonomy_test.go`.
- Evidence: decision-record.md D1 table, row A; the added entries at lines 212 and 224.
- Fix: set A to `autonomy-two-levels` and add the sentence the arbiter names. State that D, E and F get both dependencies through A, which satisfies both entries. Drop the second Open risks bullet and mark Q7 answered.

**WT3 — MEDIUM, design, `_lym/discussion/decision-record.md#D6`**
- Summary: D6 moves "the approve and seed row tables" into loomcore "out of the files they sit in", but none of its Files holds such a rule. The approve and seed code is `approveDiscussion` and `seedDiscussedRecord` in `discussionrecord.go`, which D6 does not list. Both are mostly I/O with a few error branches. The first-start and disagreeing-seed rules are already in loomcore. The tables the 2026-12-10 study named are test tables.
- Evidence:
  - `internal/loomcli/discussionrecord.go:38` and `:59`
  - `internal/loomcore/storedrecord.go` (`StoredRecordStartRefusal`), `internal/loomcore/disagreeingseed.go`
  - `internal/loomcli/recordsfamily_serial_test.go:79` and `:147`
- Fix: name the rule that moves and add `discussionrecord.go` to the Files, or drop the clause and say E cuts those two step tables to the rows that need a real commit.

**WT4 — LOW, consistency, `_lym/discussion/decision-record.md#D9`**
- Summary: the Bound says only `lym loom drive` with a live driver reaches the seams of `landingDeps`, `driftDeps` and `parentLockDeps`. The landing wiring is also built on the verb path that brings reed up first, which `lym loom step` takes at tier2 with no live driver. The claim that no tier1 verb reaches them holds: at tier1 `step` stops at reed Up.
- Evidence:
  - `internal/loomcli/arm.go:599-605` (`reed.Up`, then `wireLanding`), `internal/loomcli/sharedbootstrap.go:464-490`, `:527-528`
  - `internal/loomcli/smoke_drivingsurface_test.go:175`
  - `internal/loomcli/smoke_prebootstrap_integration_test.go:362-372`
- Not traced: I did not read the step command's own hook. The step path rests on `buildLoomShed` calling `wireLanding` and on arm.go's comment naming `run` and `step`.

**Tool calls**

1. `wireLanding`, `env.Drift` and capture call sites, with `sharedbootstrap.go`, `driftwiring.go` and `step.go` excerpts: the context showed the constructors but not which verbs reach them.
2. Declarations in `autorunapprove.go`, `seedinput.go`, `sharedbootstrap.go` and `discussionrecord.go`: the context did not show where D6's approve and seed tables sit.
3. Baseline lines in `pattern/PATTERN-test-speed.md` and tracked baseline files: the context did not show whether lowering a baseline edits a shared file.
4. `discussionrecord.go`, loomcore's `storedrecord.go`, `disagreeingseed.go` and `replacedrecord.go`, and all loomcore call sites: to see whether D6's rules had already moved.
5. `arm.go:585-625`, two smoke test excerpts and the callers of `approveDiscussion` and `seedDiscussedRecord`: the hop from a verb to `wireLanding`, and the approve and seed tests.

I created no throwaway repository.
