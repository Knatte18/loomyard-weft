# Card 4 — anchor-change-flow

**Create:**
- `plan:internal/fabriccore#AnchorChangeFacts` -> `type AnchorChangeFacts struct`
- `plan:internal/fabriccore#AnchorChangeKind` -> `func AnchorChangeKind(facts AnchorChangeFacts) string`
- `plan:internal/fabriccore#AnchorChangeLanded` -> `func AnchorChangeLanded(facts AnchorChangeFacts) bool`
- `plan:internal/fabriccore#AnchorChangeRefusal` -> `func AnchorChangeRefusal(facts AnchorChangeFacts) string`
- `plan:internal/fabriccore#AnchorRecoveryRefusal` -> `func AnchorRecoveryRefusal(facts AnchorChangeFacts) string`
- `plan:internal/fabriccore#ActionAnchorUnwire` -> `const ActionAnchorUnwire ActionKind = "anchor_unwire"`
- `plan:internal/fabriccore#ActionWeftContentMove` -> `const ActionWeftContentMove ActionKind = "weft_content_move"`
- `plan:internal/fabriccore#ActionWeftIntegrate` -> `const ActionWeftIntegrate ActionKind = "weft_integrate"`
- `plan:internal/fabriccore#ActionLymDirMove` -> `const ActionLymDirMove ActionKind = "lym_dir_move"`
- `plan:internal/fabriccore#ActionMovePathsRestore` -> `const ActionMovePathsRestore ActionKind = "move_paths_restore"`
- `plan:internal/fabriccore#ActionMoveRecordWrite` -> `const ActionMoveRecordWrite ActionKind = "move_record_write"`
- `plan:internal/fabriccore#AnchorApplyRule` -> `func AnchorApplyRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#AnchorWireRule` -> `func AnchorWireRule(snapshot Snapshot) Answer`
- `plan:internal/fabriccore#AnchorRollback` -> `func AnchorRollback(snapshot Snapshot) []Action`
- `plan:internal/fabriccore_test#TestAnchorChangeFlow` -> `func TestAnchorChangeFlow(t *testing.T)`
- `plan:internal/fabricengine#AnchorChange.runners` -> `func (c *AnchorChange) runners(rec *Mutations) map[fabriccore.ActionKind]actionRunner`
- `plan:internal/fabricengine#AnchorApplySnapshotForTest` -> `func AnchorApplySnapshotForTest(c *AnchorChange) fabriccore.Snapshot`

**Edit:**
- `internal/fabriccore#Snapshot`
- `internal/fabricengine#AnchorChange`
- `internal/fabricengine#AnchorChange.start`
- `internal/fabricengine#AnchorChange.upstreamCarriesAnotherAnchor`
- `internal/fabricengine#AnchorChange.resume`
- `internal/fabricengine#AnchorChange.changeLanded`
- `internal/fabricengine#AnchorChange.recoverUnlanded`
- `internal/fabricengine#AnchorChange.Apply`
- `internal/fabricengine#AnchorChange.moveWeft`
- `internal/fabricengine#AnchorChange.integrate`
- `internal/fabricengine#AnchorChange.rollback`
- `internal/fabricengine#AnchorChange.settleLymDirAfterLanding`
- `internal/fabricengine#AnchorChange.wireAtTarget`
- `internal/fabricengine_test#TestAnchorChange`
- `internal/fabricengine/doc.go`
- `internal/fabriccore/doc.go`

**Uses:**
- `internal/fabricengine#runRule`
- `internal/fabricengine#moveWeftContent`
- `internal/fabricengine#anchorSeams`
- `internal/fabriccore#ActionJunctionWire`
- `internal/fabriccore#ActionMoveRecordRemove`
- `internal/fabriccore#ActionWorkspaceRegenerate`
- `internal/fabriclayout#MoveRecord`

**Intent:**
The decisions of an anchor change move into a new `internal/fabriccore/anchorchange.go`, and `AnchorChange.Apply` runs its steps and their undo as core action lists through `runRule` (D3, D4).
The three-call shape (`BeginAnchorChange`, `Apply`, `Finish`), the move lock, the move record and every exported member keep their signatures, so `internal/fabriccli` and `internal/loomcli` are untouched.

`AnchorChangeFacts` holds what the change reads: the slug, the requested target and the anchors it moves between, the standing record (its anchors, kind and upstream tip), the committed marker and whether one was found, whether the fetched upstream adds commits and the two tips' anchors, whether an upstream tip is known, whether the upstream tip is in HEAD, and whether a `.lym` directory stands under the old and the new anchor;
and, as `CheckoutFacts` does, what the actions record about what they made: `Committed`, set by the content-move and integrate runners once the weft's commit or branch move has run, which `moveWeftContent` and `integrateWeft` report today.
`Snapshot` gains an `AnchorChange AnchorChangeFacts` part.
- `AnchorChangeKind` is today's kind: `integrate` when the upstream adds commits and the two tips' anchors differ, `move` when the anchors differ by path, none otherwise; `start` and `upstreamCarriesAnotherAnchor` read the facts and ask it.
- `AnchorChangeLanded` is `changeLanded`'s verdict: the committed marker is the new anchor, and for an integration the recorded upstream tip is in HEAD; an integration with no recorded tip has not landed.
- `AnchorChangeRefusal` words, in today's order and text, the refusals `start`, `resume` and `integrate` make: a standing record whose target differs from the requested one, naming the re-run of the record's target; a weft with no committed marker, naming `lym fabric reconcile`; a `.lym` directory already standing under the new anchor of a change that moves it; and an integration with no recorded upstream tip and no fetched upstream; it is empty otherwise.
  Each engine method reads the facts it needs and returns `errors.New` of a non-empty answer, a plain error as today.
- `AnchorRecoveryRefusal` words the refusal of a weft holding `.lym` under both anchors, naming both directories and the re-run, and is empty otherwise; `recoverUnlanded` asks it before touching anything.
- `AnchorApplyRule` lists the weft steps of `Apply`, each a new action kind run by the engine's existing code through `AnchorChange.runners`.
  A landed re-run moves `.lym` to the new anchor when only the old one holds it (`ActionLymDirMove`, Paths source then destination) and takes no lock, as today.
  Otherwise the rule first asks `PhaseUnderLock`, whose lock is the weft write lock `moveWeft` takes today, then unwires the old anchor (`ActionAnchorUnwire`, Path the old anchor), then moves the content (`ActionWeftContentMove`, through `moveWeftContent` with the change's `anchorSeams`) or integrates (`ActionMoveRecordWrite` with the upstream tip written first, then `ActionWeftIntegrate`, then the `.lym` move).
  A failed action ends the list; the rule then reads `Committed`: set, the failure came after the weft's commit or branch move, so `Apply` answers landed and lists no undo, keeping the record; unset, the rule lists `AnchorRollback`.
- `AnchorRollback` is the inverse list of a failure before that commit: restore the move paths to HEAD (`ActionMovePathsRestore`), move `.lym` back when the new anchor holds it, rewire the old anchor (`ActionJunctionWire`, Path the old anchor), remove the record (`ActionMoveRecordRemove`).
  It runs under the same weft write lock, as today's `rollback` runs inside `moveWeft`; as today, the first failed undo step ends the list and keeps the record, and the error names the failure and the re-run.
- `AnchorWireRule` lists the steps after the weft steps, once `runRule` for `AnchorApplyRule` has returned and released the weft write lock, as today's `wireAtTarget` runs after `moveWeft` returns: wire the junctions at the new anchor (`ActionJunctionWire`, Path the new anchor), then regenerate the workspace files (`ActionWorkspaceRegenerate`); it takes no lock.
  A failure there answers landed and keeps the record, as today.
`Apply` records in its `Mutations` exactly the entries today's steps record, kind for kind, since each runner calls the function that records them today.
`AnchorChange` gains an unexported field keeping the snapshot `AnchorApplyRule`'s run ended with, which `AnchorApplySnapshotForTest`, in `export_test.go`, returns.
`anchorSeams` still stands in for the failures a test cannot provoke; its zero value is production.

Tests.
`TestAnchorChangeFlow` is a tier0 table in `internal/fabriccore`, adding about 0.1 seconds to one `tier0` run:
the three kinds; a landed move, a landed and an unlanded integration, and an integration with no recorded tip;
each `AnchorChangeRefusal` answer (another target than the record's, no committed marker, `.lym` already at the new anchor, no upstream to integrate) and the empty answer;
the both-`.lym` refusal and the empty answer when only one stands;
the action order of a move (the lock phase asked before the unwire), of an integration and of a landed re-run (no lock phase), and the wire rule's two actions;
a failure before the commit with `Committed` unset answering not landed with the full inverse list, a failed undo step ending that list, and a failure with `Committed` set answering landed with no undo.
`TestAnchorChange` keeps the rows that need a real hub or pin a lock or a kill: the move to a subdirectory, the no-op taking no lock, the held move lock of a live change and of a dead process, the failures before and after the move commit through the seams with their re-runs, the kill and re-run, the restore failure, and the integration after a second clone.
The move row is the flow's seam test (D6): through `AnchorApplySnapshotForTest` it asserts the snapshot's phases (`under_lock`) and facts, and it asserts the printed mutations unchanged from before the move; the integration row asserts its printed mutations unchanged too (D4, D5).
The held-lock rows assert the refusal and that nothing on disk changed, not its wording, which `TestAnchorRules`' move-record rows hold.
It drops the refusal rows whose rule the core tables now hold: the validator-rejected target, the reserved segment, the target other than a killed record's, the wording-only rows of the empty marker and of the unsettled source, and the both-`.lym` row.
`internal/fabriccore/doc.go` gains the anchor change's paragraph and `internal/fabricengine/doc.go`'s "Changing an anchor" section points at it.

**ImpactSummary:** `AnchorChange`'s unexported steps are rewired onto core action lists under the same lock spans; its exported members and the anchor verbs in `fabriccli` and `loomcli` keep their behaviour and signatures, and `TestAnchorChange` sheds the rows the core table holds.

**Commit:** 4: fabric: run an anchor change's steps and undo as core action lists
