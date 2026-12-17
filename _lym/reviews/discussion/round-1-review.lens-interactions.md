```yaml
lens: interactions
outcome: reported
```

Interactions lens: checked each pair of decisions that act on the same file, state or figure.

**Pairs checked**
- D1 × D3 (B changes "the callers of the two guards") × D7 (F's files): broken. The guard callers include F's `aheadawait_integration_test.go` and `parkedrun_integration_test.go`, plus `drivewiring.go`, `arm.go`, `arbiter.go`, `arbiterconsume.go` and `cli.go`, which no task owns.
- D1 × D3 × D5 (`settledguard.go` composes `aheadCheckGotoGuard` from D's `aheadwiring.go`): broken. Moving either rule changes the other task's file or the shared caller.
- D3 × Constraints (`internal/loomcore` imports only the standard library and does no I/O) × the auto-mode assumption that engine-owned rules stay: broken.
- D6 × D1 (E's file list against the records family bar's pattern): broken.
- D7 × D1 (F's file list against the pusher bar's pattern): broken, low severity.
- D2 (every hub copy goes through `waitForFixtureProcessesToExit`) × D10 (tier1 sleep seconds 0): broken.
- D2 × D7 (A folds the driver-hub registrations; D7's criterion says "the four tier2 tests are unchanged"): partly broken, wording only.
- D2 × D3 to D7 (A rewrites registrations held in family files before B to F change them): held, because `depends_on` makes A land first.
- D1 × D9 (`export_test.go` is A's and G's alone; kept tests enter through deps constructors): held. Every family test is in package `loomcli`; only `driftwiring_test.go` is external.
- D3 × D4 (rows in `internal/landingshed`, each in its own new file): held.
- D3, D4 × D5 (`landingdeps.go` is left to D): held.
- D5 × D8 (rules move out of `landingdeps.go`; no read changes client): held.
- D10 × D3 to D7 (the family bars sum against the package target; G closes the gap): held. The bars plus the untouched 1,137 and 208 come to about 11,668. G cuts down to 10,000, and tier2 is 10,000 + 2,643 = 12,643, at or under 12,700.
- D10 × D11 × G (builder cap set from G's scan): held.
- D2 criterion (A's tier1 count does not rise) × D2's wider cleanup: held for git calls, since the cleanup polls `/proc` and runs no git.

**Findings**

1. BLOCKING · design · `decision-record.md` D1, D3, D5, D7: B, D and F change the same files, which breaks D1's rule that parallel tasks share no file.
   - D3 gives B "the callers of the two guards". Those callers are:
     - `drivewiring.go:262` and `:404`, `arm.go:538`, `arbiter.go:195`, `arbiterconsume.go:22`
     - the seam field and its wiring at `cli.go:132`, `:134` and `:232`
     - F's `aheadawait_integration_test.go:283` and `:285`, and F's `parkedrun_integration_test.go:48`, which set `parentCodeDirt` or call `settledGuard()`.
   - `settledguard.go:25` composes `aheadCheckGotoGuard` and `codeBranchHoldsOwnCommit` from D's `aheadwiring.go:213` and `:266`, and F's `aheadawait_integration_test.go:464` calls them as well.
   - So B's guard move and D's ahead-check move both change F's test file and each other's caller.
   - Fix: give the goto guards, with their callers and `aheadwiring.go`'s ahead-check guard, to one task, or make the tasks that touch them depend on each other. Name the unowned production callers in that task's files.

2. MEDIUM · design · `decision-record.md` D3 against Constraints: D3 moves "the refusals of `finalizeguard.go` and `settledguard.go`" into `internal/loomcore`, but those guards cannot go there as written.
   - The guards are typed and built from `shedengine.GotoGuard` and `shedengine.ProducerDef`.
   - They read the settle record from disk through `shedadapters.SettleLive` (`settledguard.go:66`).
   - The dirt refusal's text is `landingshed.DirtyParentRefusal` (`finalizeguard.go:35`). That is a rule `internal/landingshed` owns, and the auto-mode assumption says such a rule stays where it is.
   - The Constraint says `internal/loomcore` imports only the standard library and does no I/O (`internal/loomcore/doc.go`, and `pattern/PATTERN-leaf-packages.md` under its `internal/loomcore` heading).
   - Both guards are already pure over injected seams, with tier0 tests (`finalizeguard_test.go:20`, `settledguard_test.go:20`).
   - Fix: state what moves. For example, only `segmentBouncer`, `segmentWriter` and `latestSkipped` as functions over plain facts, with the dirt refusal staying `landingshed`'s. Or drop the guard move.

3. MEDIUM · consistency · `decision-record.md` Acceptance criteria D6 against D6's Files and D1: the records bar is measured over tests in files E may not change.
   - The bar of at most 700 runs `-run 'TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_'`.
   - That pattern selects `arrasrecord_integration_test.go:81`, `bootstrapheal_integration_test.go:23`, `stencilpins_integration_test.go:27` and `sharedbootstrap_test.go:59`. D6 names none of these files, so E cannot cut them.
   - D6's file list instead names `decisionreplace_test.go` and `recordhistory_test.go`, which hold only tier0 tests (`tiergate.Require(t, 0)` at `decisionreplace_test.go:77` and onward, and `recordhistory_test.go:38`). They are outside the bar.
   - E must reach 700 from the `recordsfamily_*` files alone, and nothing shows that share is reachable.
   - Fix: give E the files its pattern selects, or narrow the bar's pattern to E's files and restate the figure.

4. LOW · consistency · `decision-record.md` Acceptance criteria D7 against D7's Files: the same mismatch on a smaller scale.
   - The pusher pattern `TestPusher|TestNewPrePushCheckSkip|TestWaitForFixtureProcesses` selects `pusher_test.go:58` (`TestPusherDeps`) and `fixtureprocesses_integration_linux_test.go:24`. D7 names neither file.
   - D2 changes the cleanup that the second of these tests pins.
   - The bar of 723 equals today's figure, so this only misleads and costs nothing.
   - Fix: name those files, or drop them from the pattern.

5. MEDIUM · design · `decision-record.md` D2 against D10's tier1 "Sleep seconds 0": the two cannot both hold.
   - D2 sends every hub copy through `waitForFixtureProcessesToExit`.
   - That cleanup loops on `time.Sleep(fixtureProcessPoll)` whenever a process is left (`smoke_helpers_test.go:448`), which is the leftover-pusher case D2 exists for.
   - costkit counts goroutine time in `time.Sleep`, sampled once a second (`internal/testkit/costkit/costkit.go:13`, `:55`).
   - Today's tier1 zero is measured with that cleanup on only a few tier1 tests. Once it covers every hub copy and kills pushers, sampled sleep can rise above 0. D10 then refuses it, and no decision allows for it.
   - Fix: have the cleanup wait without `time.Sleep` (a timer in a select goes uncounted), or state a tier1 sleep allowance in D10.

6. LOW · consistency · `decision-record.md` D2 against the D7 criterion "the four tier2 tests are unchanged": D2 folds every family-named registration into the hub shapes, including the driver hubs. That includes `verbsDriverBootstrapRegistration` (`integration_driverbootstrap_test.go:46`) and `verbsDriverStrandRegistration` (`smoke_driverstrand_test.go:121`), which live in tier2 test files.
   - So A changes those tests' files while D7's criterion calls them unchanged.
   - Fix: say "unchanged by F", or keep the tier2 registrations out of D2's fold.

Tool calls:
1. One grep: the external test package, the `parentCodeDirt` writers, the callers of `aheadCheckGotoGuard`, how costkit counts sleep, and the users of `export_test.go`'s exports. None of these were in the reading manifest.

No throwaway repository was created.
