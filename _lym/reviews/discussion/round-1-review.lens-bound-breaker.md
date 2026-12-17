```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break each claim and bound the record states.

**Claims attacked**
- D1 "B to F share no file": broken. The guard callers B must change include F's `aheadawait_integration_test.go`, and `settledguard.go` builds its guard from D's `aheadwiring.go`.
- D1 "`export_test.go` is changed by A and G alone": held. No decision moves what it re-exports.
- D2 "the cleanup ends leftover processes, a detached pusher included": held as a mechanism.
- D2 cause "the package's longer run gives it time to exit": broken. The cleanup's own comment and the pusher's lifetime contradict it.
- D2/D7 "the four tier2 tests stay as they are": broken. D2 folds registrations that live in the tier2 test files.
- D3 "the guard refusals move into `internal/loomcore` as functions over facts": broken. The leaf-package rule forbids what they depend on, and they are already tier0 functions over injected seams.
- D3 rationale "the guards belong to the queue family": broken. No queue test reaches them.
- D6 "the path classification is still in loomcli": broken for `subjects.go`. The record-replace trailer reading in `projectrecord.go` held.
- D6 "`decisionreplace_test.go` and `recordhistory_test.go` keep their steps that need a real commit": broken. Both files are tier0 only.
- D6/D7 file lists against their family filters: broken. The filters select tests in files that no task names.
- D8 "loomcli's own git reads are `IsAncestor`, `CommitsNotIn`, history walks, `HasCommit`, a revision lookup, the broker's reflog read": partly broken.
- D8 "loomcli's reads of refs, HEAD, branches and upstreams are go-git": held. They are `RefSHA`, `HeadRef`, `CurrentBranch`, `CurrentSHA`, `UpstreamSHA` and `Upstream`, all `readGoGit`.
- D9 bound "no tier1 verb reaches the seams the deps constructors build, only `lym loom drive`": broken for the pusher deps.
- D10 tier1 sleep 0, with D2 in force: broken (likely).
- D10 tier2 arithmetic: held. 10,000 + 2,643 = 12,643 ≤ 12,700 and 10,000 + 2,681 = 12,681 ≤ 12,750; the family bars sum to 11,668, about 11,700.
- Constraints, ratchet entries for `checklist.go`, `decision.go`, `landingdeps.go` and `wiring.go`: held (`cmd/lym/filelength_test.go:40-43`).

**Findings**

1. **BLOCKING · design · D3 (`decision-record.md` D3; also Constraints' `internal/loomcore` line)**
   D3 moves the guard refusals into `internal/loomcore`, which imports only the standard library (PATTERN-leaf-packages, `internal/loomcore/doc.go`). The guards cannot move without breaking that.
   - `finalizeDirtGuard` returns `shedengine.GotoGuard`, calls `logger.Warn`, and its refusal text comes from `landingshed.DirtyParentRefusal` (`internal/loomcli/finalizeguard.go:22-37`).
   - `settledSegmentGuard` reads the settle record from disk through `shedadapters.SettleLive`, calls `loomrecipe.BouncerRunSubdir` and `loomshed.AmendmentSettledBy`, and takes `shedengine.ProducerDef` (`internal/loomcli/settledguard.go:43-142`).
   - Both are already functions over injected seams, tested at tier0 (`finalizeguard_test.go:20`, `settledguard_test.go:20`).
   - Moving the dirt refusal would also copy text `internal/landingshed` owns.
   - No queue test calls either guard; only `finalizeguard_test.go`, `settledguard_test.go` and `aheadawait_integration_test.go` do. Moving them cuts no queue git calls.

2. **BLOCKING · design · D1/D3 file ownership (`decision-record.md` D1, D3 "Files: … the callers of the two guards")**
   Counterexample to "B to F then share no file":
   - The guard callers are `drivewiring.go:262,404`, `arm.go:538`, `arbiter.go:195`, `arbiterconsume.go:22` and `aheadawait_integration_test.go:285`. The last is F's file under D7.
   - `settledGuard` composes `aheadCheckGotoGuard(codeBranchHoldsOwnCommit(...))`, defined in `aheadwiring.go:213,266`. That is D's file under D5, so a change to the composition or to the fact interface touches D's file too.

3. **MEDIUM · consistency · D2 rationale and Constraints (`decision-record.md` D2, Constraints' await bullet)**
   The record explains the whole-package pass by the longer run giving the pusher time to exit. The code says the opposite:
   - The cleanup's comment says a verb's `lym loom pusher` waits out its push interval, longer than any patience, so it is killed at once (`smoke_helpers_test.go:428-436`).
   - The pusher retries once per interval and stops only on a refused push, a hand-over, a hold, another machine's ownership or a replaced binary (`pusher.go:45-62`).
   - `tmuxkit`'s `afterRun` fails the run for each leftover process at the package's end (`internal/testkit/tmuxkit/tmuxkit.go:191-198`).

   So why the whole package passes is unexplained, and the stated cause rests on no evidence. The fix states the real cause or what remains unknown about it.

4. **MEDIUM · design · D2 against D7 and the D7/D10 criteria (`decision-record.md` D2 "Every family-named registration folds into those shapes")**
   The tier2 tests' own registrations live in their test files:
   - `verbsDriverBootstrapRegistration` at `integration_driverbootstrap_test.go:46`
   - `verbsDriverStrandRegistration` at `smoke_driverstrand_test.go:121`
   - `flowHubRegistration` at `smoke_test.go:81`

   Folding them means A edits those files. D7 and its criterion say "the four tier2 tests are unchanged".

5. **MEDIUM · consistency · D6 (`decision-record.md` D6)**
   - `decisionreplace_test.go` and `recordhistory_test.go` are tier0 only (`decisionreplace_test.go:77…902`, `recordhistory_test.go:38`). They have no steps that "need a real commit".
   - The path classification is already in loomcore: `subjects.go:55` calls `loomcore.ClassifySubjectPath`, and `subjects.go:91` calls `loomcore.PlanSubjectFiles`. D6 names `subjects.go` as a file to move it out of.

6. **MEDIUM · design · D6/D7 file lists against the filtered bars (`decision-record.md` D6, D7, Acceptance criteria D6/D7)**
   - The records bar `TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_` selects tests in `arrasrecord_integration_test.go:81`, `bootstrapheal_integration_test.go:23`, `stencilpins_integration_test.go:27` and `sharedbootstrap_test.go:59`. E's file list names none of them.
   - The pusher bar `TestPusher|TestNewPrePushCheckSkip|TestWaitForFixtureProcesses` selects `TestPusherDeps` (`pusher_test.go:58`) and `TestWaitForFixtureProcessesToExit_…` (`fixtureprocesses_integration_linux_test.go:24`). F's file list names neither.
   - A task can therefore miss its bar on tests it has no licence to change. `fixtureprocesses_integration_linux_test.go` also tests the cleanup A changes.

7. **MEDIUM · consistency · D8 (`decision-record.md` D8)**
   The list of reads loomcli "makes itself" is wrong in its specifics:
   - loomcli's non-test code calls no `HasCommit` and no `Reflog`.
   - `brokerrun.go:166,214` calls `gitexec.StopReflogs`, which stops reflog writes; it is no reflog read.
   - The revision lookup `ResolveSHA` is a go-git read (`internal/gitrepo/merge.go:308` `readGoGit`), not a git process.
   - `CommitsNotIn` is reached only through `fabricengine`'s `HeadHoldsCommitsNotIn` (`aheadwiring.go:277`, `landingdeps.go:579`, `pawlwiring.go:217`), which Scope puts out.
   - loomcli's own process-bound read is `IsAncestor` alone (`landingdeps.go:436,1119,1132`). "Pins all four" pins methods loomcli does not call.

   The conclusion may hold, but the Open risk on aim 2 rests on this evidence.

8. **LOW · design · D9 bound (`decision-record.md` D9 "Bound:")**
   `pusherVerbDeps` and `pusherDeps` (`pusher.go:194,207`) are deps constructors behind the `lym loom pusher` cobra verb. Tier1 verbs start that verb detached; the leftover pusher in Constraints proves it. So "no tier1 verb reaches the seams they build, only `lym loom drive`" is false for the pusher deps that D7's `TestPusherDeps_BoardPushCommitsTheBoardWrite` enters through.

9. **MEDIUM · design · D2 against D10's tier1 sleep bar of 0 (`decision-record.md` D2, D10 table)**
   - costkit counts the time goroutines spend in `time.Sleep` (`internal/testkit/costkit/costkit.go:13-14`).
   - `waitForFixtureProcessesToExit` polls with `time.Sleep(fixtureProcessPoll)` for up to `fixtureProcessPatience` = 10s (`smoke_helpers_test.go:410-413,448`).
   - D2 puts that cleanup on every hub copy, about 25 copy sites, each waiting on its detached `lym board sync` and push leftovers. That makes the tier1 "0 sleep seconds" bar unreachable by design, or unbounded.
   - Today only four tier1 tests use the cleanup, which is why the measured figure is 0.
   - The record states no bound on that sleep, and no evidence that the bar survives D2.

**Tool calls**
1. grep for `HasUnpushed`, the loomcore uses in E's files, the deps constructors, the queue test's entry and the pusher's exit lines: to check D8, D6, D9 and D2 beyond the manifest.
2. grep for the callers of the already-moved loomcore functions, the trailer reading in `projectrecord.go`, and `pusher.go:40-70`: to check D6's premise and the pusher's lifetime for D2.
3. grep in costkit for how it counts sleep, and for the cleanup's poll and patience constants: to attack D10's tier1 sleep bar with D2 in force.
4. No throwaway repository was created.
