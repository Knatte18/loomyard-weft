# Card 4 — run-sites-ask-table

**Create:**
- `plan:internal/sheddriver#goDriver.autonomy` -> `func (d *goDriver) autonomy() (stopclass.Level, bool)`

**Edit:**
- `internal/arbiterstop#RuleBudget`
- `internal/arbiterstop/doc.go`
- `internal/arbiterstop#TestRuleBudget`
- `internal/loomcli#circlingDeps`
- `internal/loomcli#circlingVerb`
- `internal/loomcli#finalizeCirclingVerb`
- `internal/loomcli#fullAutonomyAcceptHold`
- `internal/loomcli#circlingWayFull`
- `internal/loomcli#circlingWayFinalizeFull`
- `internal/loomcli#circlingState.preRun`
- `internal/loomcli#runAutonomy` -> `func runAutonomy(l *lymcwd.Location) stopclass.Level`
- `internal/loomcli#autonomySettingLookup` -> `func autonomySettingLookup(lookup func(module, key string) (any, error), level func() stopclass.Level) func(module, key string) (any, error)`
- `internal/loomcli#loomCLI.wire`
- `internal/loomcli#loomCLI.goDriverDepsFor`
- `internal/loomcli#driftDeps`
- `internal/loomcli#pawlDeps`
- `internal/loomcli/doc.go`
- `internal/loomcli#circlingFake`
- `internal/loomcli#circlingFake.deps`
- `internal/loomcli#TestCirclingVerb_Records`
- `internal/loomcli#TestCirclingVerb_Refusals`
- `internal/loomcli#TestCirclingVerb_AcceptsFinalizeFixReviewHalt`
- `internal/loomcli#TestAutonomySettingLookup`
- `internal/battencli#battenCLI.driverDepsFor`
- `internal/loomengine#ApplyAutonomy` -> `func ApplyAutonomy(cfg Config, level stopclass.Level) Config`
- `internal/loomengine#TestApplyAutonomy`
- `internal/driftengine#ApplyAutonomy` -> `func ApplyAutonomy(cfg Config, level stopclass.Level) Config`
- `internal/driftengine/doc.go`
- `internal/driftengine#TestApplyAutonomy`
- `internal/sheddriver#Deps`
- `internal/sheddriver#goDriver.level`
- `internal/sheddriver#goDriver.facts`
- `internal/sheddriver/doc.go`
- `internal/sheddriver#driveHaltRun`
- `internal/sheddriver#TestGoDriver_HandBackClassOfAStop`
- `internal/slackcli#wireProduction`
- `internal/slackcli#slackCLI.hookCmd`
- `internal/slackcli#slackCLI.replyHook`
- `internal/slackcli/doc.go`
- `internal/slackcli#TestWireProduction_OrchAutonomousReadsFullAsOn`
- `internal/loomcli#TestPawlDeps_AutonomousReadsFullAsOn`
- `cmd/lym#fileLengthRatchet`
- `contracts/specs/shed-recipe-spec.md`
- `contracts/stencils/bouncer/bouncer-fragment-decide-operator.md`
- `contracts/stencils/bouncer/bouncer-fragment-decision.md`
- `contracts/stencils/bouncer/bouncer-template-verify.md`
- `contracts/stencils/loom/loom-template-arbiter.md`

**Uses:**
- `internal/stopclass#Decide`
- `internal/stopclass#ActionAcceptHeld`
- `internal/stopclass#ActionBudgetAccept`
- `internal/stopclass#ActionDiscussion`
- `internal/stopclass#ActionRaddleProposal`
- `internal/stopclass#ActionDriftJudge`
- `internal/stopclass#ActionBeamDrained`
- `internal/stopclass#ActionSlackOperatorOnly`
- `internal/hubgeom#Autonomy`
- `internal/hubgeom#AutonomyWithRefusal`
- `internal/loomcli#TestRunAutonomy_ForcesTheRunsKeysOverARealHub`

**Intent:**
Make every Go site of a run, its review and its wiring that decides by autonomy level ask the action table through `stopclass.Decide` and never compare a level itself (D4).

- The arbiter's budget accept: `RuleBudget` leaves the accept open only where `Decide(ActionBudgetAccept, level, true)` is `lym`, at `halts`.
  Its closed line names the verdict: "the accept is closed: the settlement table's verdict for an arbiter's accept past a spent budget at autonomy level `off` is none".
  `TestRuleBudget` (tier0) already holds a green-round row at each level: those three rows are renamed to `off`, `halts` and `full`, and the table gains a `wantClosedText` field that the `off` and `full` rows set to the verdict text above, so the D4 criterion's budget half asserts the verdict named in the message as well as the accept open at `halts` alone.
  No row is added.
- The circling accept: `circlingDeps.autonomy` (a field: it now returns the level, whether it read, and the read's refusal from `hubgeom.AutonomyWithRefusal`) is wired in `circlingState.preRun` with no fallback of its own.
  `circlingVerb` and `finalizeCirclingVerb` refuse the accept where `Decide(ActionAcceptHeld, level, read)` is `held`: at `full`, and at an unread level through the row's unread column `full`.
  The refusal reads "round <n> at <row> <what it holds>, and the settlement table's verdict for this accept at the run's beam.autonomy <level> is held, so no accept passes it; <way forward>".
  At an unread level `<level>` reads "that does not read (<the read's refusal, or the cause the lym log names>)", so the operator sees which file and value to fix.
  `circlingWayFull` and `circlingWayFinalizeFull` keep their ways forward, say an accept passes once beam.autonomy reads a level whose verdict for it is not held,
  and, as the `held` verdict asks, name holding the run with `lym tender pause <slug> --hold "<note>"` and posting the `[operator] held` line until the operator's word.
  The input reaching it: an accept on a Bouncer escalation whose facts hold an open BLOCKING finding, a red live gate or an unread input, with the arbiter's hold ended, every earlier check passing.
  At `halts` the verdict is `orch` and at `off` `operator`: both record the accept, the latter on the operator's word as the orch relays it, so neither refuses.
  `fullAutonomyAcceptHold` keeps naming what the round holds; its doc no longer names the level.
  `circlingFake` gains an unread flag, and `circlingFake.deps` answers it.
  `TestCirclingVerb_Refusals` (tier0) gains rows for an unread level over an open BLOCKING finding, a red gate and an unread input, each refused naming `held`, and its two full-level rows assert `held` and the hold verb in the message;
  `TestCirclingVerb_Records` gains rows accepting a round with an open BLOCKING finding at `halts` and at `off`; `TestCirclingVerb_AcceptsFinalizeFixReviewHalt` gains the unread level refusing the Finalize accept over open findings.
  These are the D4 criterion's accept half.
- The Bouncer's bound: in `loomCLI.wire` the `FullAutonomy` seam answers `Decide(ActionAcceptHeld, level, read) == VerdictHeld` over `hubgeom.AutonomyWithRefusal`, the same answer it gave.
- The driver: `sheddriver#Deps`'s `Autonomy` field now answers the level and whether it read, so an unread level reaches the accept-held row as unread, not as the `off` that `hubgeom.Autonomy`'s failure reads.
  `loomCLI.goDriverDepsFor` and `battenCLI.driverDepsFor` wire it from `hubgeom.AutonomyWithRefusal`.
  `plan:internal/sheddriver#goDriver.autonomy` answers that pair, a nil seam answering `off` read; `goDriver.level` returns its level, `off` when unread, for `Settle` as today.
  `goDriver.facts` asks `AwaitsOperator` where `Decide(ActionAcceptHeld, level, read)` is `held`, where it compared with `stopclass.LevelFull`: at `full` and at an unread level.
  `driveHaltRun`'s run gains an unread flag its `Autonomy` seam answers, and `TestGoDriver_HandBackClassOfAStop` (tier0, under 1 second added) gains a row: an awaiting escalation with an unread level routes to the operator as at `full`.
- The Discussion and raddle keys: `runAutonomy` returns the run's level, `hubgeom.Autonomy`'s failure reading off as before.
  `loomengine.ApplyAutonomy` forces `motif.discussion.interactive` off where `Decide(ActionDiscussion, level, true)` is `lym` and `loom.raddle.auto_approve` on where `Decide(ActionRaddleProposal, level, true)` is `lym`.
  `driftengine.ApplyAutonomy` sets `Autonomous` and forces `drift.judge_ask_parent` and `drift.judge_interactive` where `Decide(ActionDriftJudge, level, true)` is `lym`.
  `autonomySettingLookup` takes the level and answers a forced key where that key's row reads `lym`: the raddle row for loom's, the Discussion row for motif's and the drift row for drift's.
  `loomCLI.wire` and `driftDeps` pass the level.
  `TestApplyAutonomy` in each engine and `TestAutonomySettingLookup` hold one row per level, `off` keeping the layered values (tier0, under 1 second added together).
- The drain notice: `pawlDeps`'s `Autonomous` seam answers `Decide(ActionBeamDrained, level, true) == VerdictLym`.
- The Slack hook: `wireProduction`'s `orchAutonomous` answers `Decide(ActionSlackOperatorOnly, level, true) == VerdictLym`.
  Both answer what `On` answered, so `TestPawlDeps_AutonomousReadsFullAsOn` and `TestWireProduction_OrchAutonomousReadsFullAsOn` keep their assertions, and `TestRunAutonomy_ForcesTheRunsKeysOverARealHub` passes unchanged.
  The two tests' docs say the seam asks whether the autonomy is halts or full where they say "is on".
  The `hook` command's help in `slackCLI.hookCmd` and `slackCLI.replyHook`'s doc read "while the orch's autonomy is halts or full" where they read "while the orch's autonomy is on".
- File length: `internal/loomcli/wiring.go`, `internal/sheddriver/drive.go` and `internal/loomengine/config.go`, which holds `loomengine.ApplyAutonomy`, are on the file-length ratchet at exactly their line counts, so none grows.
  When one shrinks, its `fileLengthRatchet` entry drops to the file's new count in the same commit.
- Each package doc that names `full` or `true` as what a site checks says the site asks the settlement table.
- The texts that state the accept bound, `contracts/specs/shed-recipe-spec.md`, the three Bouncer stencils and the arbiter stencil's body, say the bound is the settlement table's `held` verdict for an accept over an open BLOCKING finding, a red gate or an unread input, at `full` or a level that does not read.

**ImpactSummary:** Eight sites across loomcli, battencli, arbiterstop, sheddriver, slackcli and two engines' `ApplyAutonomy`; each answers what it answered before except the refusal texts, which now name the verdict and the hold, and the driver's unread level, which now fails closed like the circling verbs and the Bouncer.

**Commit:** 4: Make the run and review sites ask the settlement table
