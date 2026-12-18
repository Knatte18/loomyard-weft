```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what each change in the diff forces outside its own lines, and found four members of those sets that the diff leaves wrong.

**Per change, the set found and whether it is covered**

- **`stopclass.Settle` loses its level parameter.** Callers: `internal/sheddriver` (`landingrerun.go`, `stopidentity.go`), `internal/hubview/inbox.go`. Tests: `stopclass_test.go`, `inbox_test.go`. Docs: `stopclass/doc.go`, `sheddriver/doc.go`, the settlement-table paragraph of `docs/overview.md`. Covered, except the glossary entry (F4).
- **The rows D2 and D3 remove, and `removedAutonomyRows`.** A grep over Go, md and yaml outside `docs/research` finds the removed row ids only as settle-action names (`landing-rerun` in `shedrun`, `sheddriver`, `reportengine`). Those are not rows. The overview table, `pattern/` files and stencils are all edited. The config cell readers skip removed rows at both call sites (`autonomycells.go:111`, `:275`). Covered.
- **The held verdict, the `[operator] held` line and `RoundHeld` removed.**
  - Covered: `autonomyengine` (`held.go`, `item.go`, `module.go`); the beamcli wiring; `loomcli` (`circling.go`, `wiring.go`); `shedadapters`; `sheddriver`; the stencils `autonomy-verdict-held`, `bouncer-fragment-decide-operator` and the arbiter template; `orch-role.md`'s cell-list line.
  - Not covered:
    - `orch-role.md`'s "Holding a run" and "Reaching Slack" sections (F1).
    - `dobbyengine/state.go:163` and `operatorposts.go:1`, which still describe "an orch's held line". These follow F1.
- **Run-level calls move to the orch** (`role-run-calls.md`, `orch-role.md`, the autonomy kind stencils). Covered, except the tmux-tier rule this diff narrowed (F2).
- **`autonomy-kind-gate-hold` is rewritten as the gate-slot fragment.** The item kind `KindGateHold` and the `[dobby notice]` text in `orch-role.md` lines 157–160 agree with it. The command in the fragment lacks its slug (F3).
- **The error envelope gets a `refusal` key** (`stepErrFields`, `shortStepErrFields`, the loop envelope). Readers: `sheddriver.parseDriveStop`, `stopFromStatus`. Docs: `shed-template-driver.md` lists the key and the loom step help in `loomcli/cli.go` names it. Tests: `step_test.go`, `steprecord_test.go`, `loop_test.go`. `shed-template-driver-guide.md` and `shed-template-tackler.md` name only `transient` and need nothing. Covered.
- **The `Refusal` field on the status and the failed stop.** `persistFailed` already writes `RefusalOf(err)` (`shedengine/run.go:411`). The loop's `WriteFailedStop` gains the field. `recordedHalt` reads the halt facts off the stop record for a failed stop (`battencli/dobbynotice.go:325–352`). Covered.
- **The operator-step class.** Producers: `refusedStart` and `checkHostGit` mark it. Readers: `classOf`, `decideDrive`, `knockOffHaltLine`/`operatorStepWay`, `autonomyengine.operatorHoldNote`. Docs: `stopclass.go`'s ClassOperatorStep comment, `sheddriver/doc.go`. The socket-probe and prime refusals stay unmarked (`tenter.go:208–221`, `:238–240`). Covered.
- **`blocking_escalates` now defaults to true.** `shed-recipe-spec.md`, the verify stencil comment, the `docs/overview.md` line and the reinterpretation text in `loomengine/reinterpret.go` are edited. The shipped recipes (arras, sampler, darn) set the key true explicitly. Covered.
- **The autonomy module relays at every level; `Direct` and `StampAutonomy` stamps are gone.**
  - Covered: `PATTERN.md`'s autonomy-module entry and `pattern/PATTERN-autonomy-module.md`, `PATTERN-autonomy-table.md`, `orchroute` and its test, the glossary module line, the overview.
  - `orchcli.StampAutonomy` is still used inside its own package (`notify.go:106`), which this diff does not change.
- **Removed seams** (`Pawl.Autonomous`, `Env.SpentBudgetEscalates`, `Env.HardCapOperatorAlone`, `KnockOff.Level`, `Piecer.Level`, `FileRecurringLevel`, `ArbiterSeam.AwaitsOperator`, `Readers.Autonomy`). The `intentionallyNil` maps in both `battencli` and `loomcli`, `envkit`, the `shedrecipe` fixtures, the import allowlists and the file-length ratchet are all updated. Covered.
- **Rows the record keeps** (`orch-wake`, triage, intake, `raddle-proposal`). Their level wording in `template.yaml` and `loomengine/template.yaml` correctly stays. Covered.
- **Commit trailers.** No `Pattern-Departure:` trailer appears in the range. The `Loosened-Check:` trailers belong to the other lenses and the handler.

**Findings**

- **F1 — MEDIUM, consistency** — `contracts/orchrole/orch-role.md:239-249`. "Holding a run" still has the orch post an `[operator] held <slug>:` line to Slack and keep every hold "until the operator's word"; "Reaching Slack" still lists "a held line". The new "Settling a run's stops" section (same file, around line 181) has the orch settle stops in the operator's place and report each hold in its pane. D3 asks for that pane report. The orch now reads two contradicting rules for its own holds. Line 228 ("the run at its halt or held round") and line 185 ("as a held round past its budget does") still lean on the removed held-round notion. `dobbyengine/state.go:163` and `operatorposts.go:1`, which describe "an orch's held line", go stale with whatever fix lands here.
- **F2 — MEDIUM, consistency** — `contracts/orchrole/role-run-calls.md:22-23`. The tmux-tier rule loses the option "ask the operator for that run", leaving only naming a package's or one test's run as proof. The answer key does not ask for this change. Only the operator can grant a whole tmux-tier run: the rubric's own deferral path has the parent ask the operator for it. The orch role no longer offers that route, so a run that truly needs the whole tier has no way forward.
- **F3 — LOW, consistency** — `contracts/stencils/autonomy/autonomy-kind-gate-hold.md:4`. The rewritten fragment tells the orch to hold the run with `lym tender pause --hold`, with no `<slug>`. The verb takes the run's slug, as `orch-role.md:241` and the piecer verb text in `dobbyengine/piecer.go` both write it.
- **F4 — LOW, consistency** — `internal/heddleengine/glossary.md:40`. The "settlement table" entry still says it decides "per stop class or action and autonomy level". After this diff a stop class's verdict is the same at every level. `docs/overview.md`'s "Autonomy" section was corrected to "per stop class … the same at every level, and, per action and level"; the glossary entry was not.

**Tool calls**

1. A grep for leftover held, full-autonomy and stamp wording across contracts, docs, heddleengine and internal. The context had no repository-wide search for these phrases.
2. A grep of `docs/overview.md`, the role files and the stencils for level-gated knock-off, piecer and arbiter wording. Needed to check the doc set beyond the diff hunks.
3. `orch-role.md` lines 155–162, and a grep for envelope key lists in docs and stencils. Needed to check the gate-hold role text and every reader that lists the envelope keys.

I created no throwaway repositories.
