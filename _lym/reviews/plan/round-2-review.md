---
verdict: BLOCKING
findings:
  - id: F6
    severity: BLOCKING
    class: design
    location: "_lym/plan/09-root-cut.md:48"
    summary: Cards 9, 14 and 20 and the overview call the post-cut redundancy report the proof that no deleted test held a rule alone, and have the coder restore cases for blocks it shows uncovered; the report prints no blocks and compares no two runs, so the check can never fail.
    fix: "Keep every run, its -out path and the recorded stderr line. Change the deletion rule in card 9 (steps 1, 2, 5), card 14 (steps 1, 2, 5), card 20 (steps 1, 2, 5) and the overview's Deletion by report bullet. (1) Step 1 records the whole candidate table, the Covering tests column included, not only the test names. (2) Step 2 deletes a listed candidate only when every test its Covering tests column names stays after the cut, a row marked Removable included, since the cut also deletes tests outside the removable set. A deletion the table does not list (a test under Kept, a wording pin, a lower package's answer, a past finding) names in the change description the staying test or row that reaches the same branch, read in the code, or why it guards nothing. (3) In step 5, drop the sentences from 'When it shows a block' to 'until no such block is left'. Say instead that the after run lists only tests that remain and prints no covered blocks, so it cannot show lost coverage, and that step 5 checks with grep that every covering test named for a deleted candidate still exists. (4) In the overview, replace 'The report run after the cut is the proof that no deleted test held a rule alone' with that covering-test rule. The parent's entry calls the after run the proof; cmd/testtiming has no output that shows a lost block, so the after run stays as recorded evidence only. Unverified: that the covering-test rule leaves enough deletable tests for each card's bar."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
---

### [BLOCKING] The deletion proof reads something the redundancy report does not print

**Location:** `_lym/plan/09-root-cut.md:48` (step 5); the same step in `14-claude-cut.md` and `20-codex-cut.md`; the last sentence of the overview's Deletion by report bullet.

**Issue:** Each step 5 says the second run "is the proof that no deleted test was the only holder of a rule".
It then says: "When it shows a block of the package that no kept test covers and a deleted test covered, restore that test's case".
`renderPackage` in `cmd/testtiming/redundancy.go` writes a test count with timings, a candidate table, a Kept list and a "No coverage" list of tests.
It writes no coverage block, and it knows nothing about a test that is no longer there.
A coder therefore finds nothing to restore after any deletion, and records the cut as proven.
Step 2 also deletes any listed candidate that a kept row is judged to hold, without reading the table's Covering tests or Removable columns.
`PATTERN-test-speed` states that only the removable set may be deleted together.
The sentence on the proof sits on a line the last fix rewrote; the restore instruction under it predates that fix.

## Focus questions

- Card 6's attach steps: no defect. A running record with every output file present reads attachable and is harvested. A live strand under a terminal record is respawn-eligible and removed once. `seedAttachRunOpts` sets the record fields both steps need.
- Aggregate goal: the overview and cards 9, 14 and 20 state the same figures and name the kept tests. Whether each figure is reachable was not measured.
- Card 11's `TestBatchingNudge` rows: each has a stated home; one gap is listed below.
- The `-out` path and recorded evidence match the parent's latest entry.
- Inventory rows: cards 9, 14 and 20 update them, the `envfile_integration_test.go` citation included.

## Defects outside this round's reach

This round is incremental, so these are not findings: each sits on unchanged text or is below BLOCKING.
They were read in the code.
The first two would be BLOCKING in a full round, and the parent should see them before the plan is approved.

- **Card 5, fork-audit rows cannot run as written.** `checkRequirementsAtStart` (`requires.go`) refuses a `ForkSubagents` spec over an engine with no `Supports`. Neither `fakeEngine` nor `bareEngine` has one, so `Runner.Start` fails for both rows and `Wait` is never reached. The audit succeeds through `supportingEngine`; the "cannot audit" error is reachable through an attach harvest of a record with `forkSubagents` and its output files present. Card 5 also reads `SessionState` and the run record after a Done, and card 7 reads the record's launch: `finalize` removes the run dir unless `Spec.KeepPane` is set.
- **Card 13 drops the only shell runs of two deny commands.** `TestStandingDenies_RenderedCommandsGrepThePayload` also runs the read-only edit deny and the subagent worktree-isolation deny. The card names only `machine-sleep`, `shell-edit` and `computed-rm`. `settings_test.go` checks the isolation deny's text only.
- **Card 13 drops further branches.** The open Stop hook rows (`creelOpenStopHookCommand`), the env file's windows-form rows and its unset or empty `PATH` rows are absent from its mapping. The six turn-hook exit-status cases become one row.
- **Card 13's `!windows` reason is false.** `hookcmd_integration_test.go`, `statusline_integration_test.go` and `envfile_integration_test.go` carry no build constraint today. `proc.IsAlive` exists on both platforms and would avoid `syscall.Kill`.
- **Card 19 cannot keep the process count.** The replaced tests start 26 commands through `execkit`, which equals `codexengine`'s before figure. A row "per rendered guard kind of `installedGuards`, matching and not" starts more, so D5's acceptance fails. Card 20's remedy (one command per row) changes nothing.
- **Card 6** asserts gate entry states and attempts in the run record. `RunState` holds no gate field, and the run dir is gone after Done.
- **Card 11** does not pin its one firing sliced-read row. If it is the short-file row, the earlier-message scan left in `sliceBreach` has no test, and card 14's first report run comes too late to notice.
- **Card 16** does not keep `LineRangeReadWithoutItsItemAtTheBoundIsSilent`, the row that reaches `awaitRollout`'s bound.
- **Card 1** misses the function-local hider `auditHidden` in `wait_test.go`; card 9's step 4 rule would still require it gone.
- **Card 10** does not move `styledBox` (`session_test.go`), a pane line builder.
- **Card 15** says each payload constant is read by one test file; `events_test.go` and `hookrun_test.go` both read them.
- **Card 8** says `TestStartup_DiedStartLaunchesAgain` asserts a record naming the new strand. It does not, and `fakeReed` answers both launches with one canned strand.
