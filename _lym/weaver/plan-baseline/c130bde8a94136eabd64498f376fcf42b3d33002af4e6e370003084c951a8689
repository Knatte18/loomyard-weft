# Card 3 — settlement-action-table

**Create:**
- `internal/stopclass#Action`
- `internal/stopclass#SettingKey`
- `internal/stopclass#VerdictHeld`
- `internal/stopclass#VerdictSetting`
- `internal/stopclass#VerdictNone`
- `internal/stopclass#ActionResume`
- `internal/stopclass#ActionDecisionAdd`
- `internal/stopclass#ActionDesignQuestion`
- `internal/stopclass#ActionAcceptClean`
- `internal/stopclass#ActionAcceptHeld`
- `internal/stopclass#ActionBudgetAccept`
- `internal/stopclass#ActionScopeNote`
- `internal/stopclass#ActionCancel`
- `internal/stopclass#ActionHold`
- `internal/stopclass#ActionDarnFromTriage`
- `internal/stopclass#ActionDarnFromNote`
- `internal/stopclass#ActionReleaseDraft`
- `internal/stopclass#ActionQueueMove`
- `internal/stopclass#ActionPromoteSketch`
- `internal/stopclass#ActionDiscussion`
- `internal/stopclass#ActionRaddleProposal`
- `internal/stopclass#ActionSplitApproval`
- `internal/stopclass#ActionMotifFromNote`
- `internal/stopclass#ActionProjectOrWide`
- `internal/stopclass#ActionProfileOrProject`
- `internal/stopclass#ActionSetAutonomy`
- `internal/stopclass#ActionSetTriageKeys`
- `internal/stopclass#ActionSetOtherKey`
- `internal/stopclass#ActionSetHubWideKey`
- `internal/stopclass#ActionEndReview`
- `internal/stopclass#ActionChase`
- `internal/stopclass#ActionSeverePost`
- `internal/stopclass#ActionIntake`
- `internal/stopclass#ActionDriftJudge`
- `internal/stopclass#ActionBeamDrained`
- `internal/stopclass#ActionSlackOperatorOnly`
- `internal/stopclass#KeyAutonomy`
- `internal/stopclass#KeyTriageCadence`
- `internal/stopclass#KeyTriageTypes`
- `internal/stopclass#KeyTriageBatchMin`
- `internal/stopclass#KeyTriageBatchCount`
- `internal/stopclass#KeyDiscussionInteractive`
- `internal/stopclass#KeyRaddleAutoApprove`
- `internal/stopclass#KeyDriftJudgeAskParent`
- `internal/stopclass#actionRow`
- `internal/stopclass#actionTable`
- `internal/stopclass#actionOrder`
- `internal/stopclass#Actions`
- `internal/stopclass#Decide`
- `internal/stopclass_test#TestDecide_ActionRows`
- `internal/stopclass#TableActions`

**Extends:**
- `internal/stopclass#Verdict`
- `internal/stopclass/doc.go`
- `pattern/PATTERN-leaf-packages.md`

**Intent:**
Give the settlement table in `internal/stopclass` action rows beside its stop class rows (D3), so each level-dependent action lym or the orch takes has one verdict per level.
No Go site asks the rows yet; cards 4, 5 and 8 make them ask.

- `Verdict` gains `plan:internal/stopclass#VerdictHeld`, `plan:internal/stopclass#VerdictSetting` and `plan:internal/stopclass#VerdictNone` beside lym, orch and operator, each documented with the behaviour every site that asks a row gives it:
  `orch` the orch alone, with a why; `operator` only on the operator's word, the orch proposing or relaying, a verb run acting on that word; `held` nobody, a verb refusing and the orch holding the run and posting its `[operator] held` line;
  `lym` lym alone with no ask; `setting` the layered key the row names decides, as today; `none` nobody at that level.
  An `operator` cell at `full` is no ask: the orch holds the run or leaves the entry, as its role text says.
- `plan:internal/stopclass#actionRow` holds a row's text, the `plan:internal/stopclass#SettingKey`s its text names, one verdict per level of `stopclass.Levels`, the key a `setting` cell names, and the unread level: its most restrictive column.
  A row's text names a key only as a `%s` placeholder filled in key order, so `internal/stopclass` names no config key; the `Key…` constants are symbolic ids a caller maps to a key's display name.
- `plan:internal/stopclass#actionTable` holds D3's rows and cells as the decision record lists them, in `plan:internal/stopclass#actionOrder`, which `plan:internal/stopclass#Actions` returns:
  resume, decision-add, design-question, accept-clean, accept-held (`operator`, `orch`, `held`), budget-accept (`none`, `lym`, `none`), scope-note, cancel, hold,
  darn-from-triage, darn-from-note, release-draft, queue-move (`operator` at every level), promote-sketch, discussion (`setting` naming KeyDiscussionInteractive, `lym`, `lym`),
  raddle-proposal (`setting` naming KeyRaddleAutoApprove, `lym`, `lym`), split-approval, motif-from-note (`operator`, `operator`, `orch`), project-or-wide (`operator` throughout),
  profile-or-project (`operator` throughout, its text naming KeyAutonomy and the four triage keys), set-autonomy and set-triage-keys (`operator` throughout), set-other-key (`operator`, `orch`, `orch`),
  set-hub-wide-key and end-review (`operator` throughout), chase (`none`, `lym`, `lym`), severe-post (`none`, `none`, `lym`), intake (`none`, `none`, `lym`).
  Three rows join for the Go sites D3 lacks, each with today's behaviour as its verdicts, as D4 asks:
  drift-judge, "a Drift judge rules with the run's parent and never an operator interview" (`setting` naming KeyDriftJudgeAskParent, `lym`, `lym`), the force today's `driftengine.ApplyAutonomy` applies;
  beam-drained, "post `[beam drained]` to the orch once a beam's work is done" (`none`, `lym`, `lym`), today's `pawlengine` drain gate;
  slack-operator-only, "post to Slack only the orch's replies that open with `[operator]`" (`none`, `lym`, `lym`), today's `slackcli` hook gate.
  The unread level is `full` for accept-held, whose `full` cell is `held`, failing closed as the Bouncer's bound does today, and `off` for every other row.
- `plan:internal/stopclass#Decide` answers the row's verdict at level, or at the row's unread level when read is false.
  It panics on an action or level outside the constants, which only a caller's bug produces, as `Settle` does.
- The stop class rows and `Settle` keep their verdicts.
- The package doc says the table decides stop classes and actions alike, and that `Decide` is the one reader of the action rows.
  The `internal/stopclass` paragraph of `pattern/PATTERN-leaf-packages.md` gains the sentence that the package also holds the autonomy levels, the action rows and the alias reader, as the decision record's constraint asks.

`plan:internal/stopclass_test#TestDecide_ActionRows` (tier0, well under 1 second added) is one table test: a row per action with its cells at `off`, `halts`, `full` and its unread verdict.
It pins every cell of the accept, arbiter budget, queue-move, motif-task, project, profile-and-project, beam.autonomy, triage-key, raddle, Discussion and severe-post rows from D3, and the three added rows.
It fails on an action `Actions` holds that the table test lacks, or on one it lists that `Actions` lacks, as `TestSettle_TableRows` does for classes, so an action row without a verdict at every level fails.
`plan:internal/stopclass#TableActions`, beside `TableClasses` in the package's `export_test.go`, returns the keys of `actionTable`;
the test also fails when they differ from `Actions`, so a row held in the table but missing from `actionOrder`, which `RenderActions` would leave out, fails too.

**ImpactSummary:** Additions only inside the leaf package `internal/stopclass` and its background paragraph; no caller exists yet, so nothing outside changes behaviour.

**Commit:** 3: Add the action rows to the settlement table
