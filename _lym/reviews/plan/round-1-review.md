---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/03-bouncer-hooks-split.md:3
    summary: "PATTERN-file-length: cards 3, 5, 7, 8 and 13 edit files the ratchet in cmd/lym/filelength_test.go lists at their exact counts (bouncer.go 2412, landingshed/finalize.go 1669, loomcli/wiring.go 1663, sheddriver/drive.go 1148, boardengine/render.go 1110), yet no card states a line budget or targets the ratchet. Card 3 turns one hook into two in bouncer.go and wiring.go, card 13 adds a file to renderFiles, and card 8 deletes autonomyKeyName, so the guard fails on growth past an entry and on a shrink below one."
    fix: "Add `cmd/lym#fileLengthRatchet` under **Edit:** in cards 3, 5, 7, 8 and 13. Give each of those cards' Intent one sentence: for each ratchet-listed file the card changes, it keeps that file at or under its entry, and where the file ends below the entry it lowers the entry in `fileLengthRatchet` to the new count (an entry at or under 1000 is removed). Card 13 keeps `internal/boardengine/render.go` at or under 1110 by putting `renderAutonomyPage` and the page's file list in a new file of boardengine, so `renderFiles` takes one line at most, offset in the same file. Card 3 keeps `bouncer.go` and `loomcli/wiring.go` at or under their entries by tightening the doc comments it rewrites. These target additions pass `lym loom validate-plan --overlay` together with the fixes of F2, F3 and F5."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/05-autonomy-cells-config.md:52
    summary: "Card 5 says a later write refuses a file that already holds a disallowed override, and its second TestConfigOverRealHub row (Bolt beam.yaml seeded with queue-move@full: lym, then --set autonomy=off) expects that refusal. It cannot fire: setChecked and writeHubWide refuse only through newLoadFailure, which passes when the check fails with the same error before and after the write (internal/configcli/configcli.go:391-396, 414-416; hubwide.go:458-464). So D8's refusal 'So does the config check on a file holding one' and its acceptance criterion are not carried."
    fix: "In card 5 add `internal/configcli#setChecked` and `internal/configcli#writeHubWide` under **Edit:**. State in its Intent that, on a beam write, after the write's own newLoadFailure check, configcli runs the `autonomy_cells` check on the resulting stack alone (dobbyengine's cell check over the stacked layers, the same one `CheckWrite` runs). It refuses the write and rolls the file back whenever that check errs, whatever the check gave before the write. So a write over a file holding a disallowed entry is refused, naming the entry's allowed verdicts and the write that lands in its file. An `--unset` of that entry passes because the after-state holds none. Keep the seeded test row. Unverified: whether `writeHubWide`'s rollback path takes a refusal from a second check the same way it takes newLoadFailure's; the fixer reads `writeHubWide` from line 450."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/12-resolved-autonomy-table.md:31
    summary: "Card 12 relies on card 7 (readAutonomy takes the Reading that the re-signed hubgeom.AutonomyWithRefusal returns) and on card 8 (its test wants accept-held at full with shipped orch), but its After lists only 9-row-enforcement, which follows only card 3. Card 13 relies on cards 5 and 7 (its tier1 case runs beam --set autonomy_cells.queue-move@halts=operator, and hubgeom.BeamModes fills RootCells from card 7's reading), but its After lists only 12-resolved-autonomy-table. No ref of either card shows these edges, so a batch may schedule them first."
    fix: "In card 12's **After:** add `7-readers-carry-the-reading` and `8-cells-move` beside `9-row-enforcement`. In card 13's **After:** add `5-autonomy-cells-config` and `7-readers-carry-the-reading` beside `12-resolved-autonomy-table`. Checked with `lym loom validate-plan --overlay` together with F1, F2 and F5."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/08-cells-move.md:66
    summary: "Card 8 keeps TestModule_HoldsARoundTheTableHoldsAtFull's hold by faking Deps.Level with an accept-held@full override, but the hold comes from the test's own HeldRound closure, which calls arbiterstop.RoundHeld(level, facts) (internal/autonomyengine/held_test.go:64-66). holdsAt asks the closed held-round-hold row, so the Deps.Level override never reaches RoundHeld; after card 8 the closure's reading holds no override, RoundHeld answers not held, and the test fails. The file comment at held_test.go:1 also becomes false."
    fix: "In card 8's Tests list, reword the TestModule_HoldsARoundTheTableHoldsAtFull bullet. The test passes `stopclass.Reading{Level: stopclass.LevelFull, Read: true, Overrides: map[stopclass.Cell]stopclass.Override{{Action: stopclass.ActionAcceptHeld, Level: stopclass.LevelFull}: {Verdict: stopclass.VerdictHeld}}}` to the `arbiterstop.RoundHeld` call in its `HeldRound` closure, and fakes `Deps.Level` with the same reading. The file comment of `held_test.go` then names a run held under an `accept-held@full` override."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-cells-move.md:3
    summary: "Card 8 moves accept-held at full to orch, which falsifies two package docs no card edits: internal/loomcli/doc.go:167-168 ('That verdict holds at `full` and at a level that does not read') and internal/sheddriver/doc.go:42 ('at full autonomy or a level that does not read'). Cards 3, 4, 7 and 10 list them only under Uses."
    fix: "In card 8 add `internal/loomcli/doc.go` and `internal/sheddriver/doc.go` under **Edit:**. Its Intent rewords both sentences: the held verdict holds under an `accept-held` override, an unread override place or a level that does not read. To satisfy uses-later-target, drop `internal/loomcli/doc.go` from card 3's **Uses:**, and drop both `internal/sheddriver/doc.go` and `internal/loomcli/doc.go` from the **Uses:** of cards 4 and 7. Adding the two targets to card 8 alone fails uses-later-target against cards 3, 4 and 7. With those Uses dropped, the change passes `lym loom validate-plan --overlay` together with F1, F2 and F3."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/15-glossary-docs-pattern.md:26
    summary: "Card 15 rewrites parts of docs/overview.md's Autonomy section but leaves two sentences that card 14 makes false: line 2452 'A role rule that leaves a step to the operator names the levels it holds at, and at `full` gives way to the table.' and line 2517 'and each of its rules that leaves a step to the operator names the levels it holds at.'"
    fix: "In card 15's docs/overview.md paragraph, name both sentences and reword them: a role rule that leaves a step to the operator names the table row by id and points at `lym beam autonomy`, and the prompt stays the same at every level and under every override."
  - id: F7
    severity: LOW
    class: scope
    origin: handler
    location: _lym/plan/14-prose-names-rows.md:33
    summary: "Card 14 maps role-beams.md's level-named steps to `project-or-wide` and `end-review`, but role-beams.md:90 ('`lym batten cancel <slug> --remove`, at `off` and `halts` on the operator's word') is a cancel step, so after card 14 it either keeps naming levels or names the wrong row. The `end-review` steps at role-beams.md:63-64 and 79-81 name no level."
    fix: "In card 14's paragraph on role-intake.md, role-beams.md, role-triage.md and role-slack.md, list role-beams.md's rows as `project-or-wide` (line 11, making a beam) and `cancel` (line 90, the cancel --remove repair), keeping `end-review` only where a rule names a level."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/05-autonomy-cells-config.md:61
    summary: "Card 5's new set-autonomy text, 'set %s or %s, in a worktree's beam.yaml or a task's `run_settings`', says beam.autonomy_cells can be set in a task's run_settings, which card 5's own Guard category and D8 refuse."
    fix: "In card 5's table-text paragraph, change the set-autonomy text to \"set %s in a worktree's beam.yaml or a task's `run_settings`, or %s in a beam's or the prime's beam.yaml\", with keys `KeyAutonomy` then `KeyAutonomyCells`, and carry the same text in the `docs/overview.md` block."
  - id: F9
    severity: LOW
    class: design
    origin: handler
    location: _lym/plan/08-cells-move.md:67
    summary: "Card 8 plans a new TestCirclingVerb_Records row that records an accept over an open BLOCKING finding at full with no override. Card 10's last TestWiring_SeamsReadConfigAndRecordsOverAPairHub step, which D2/D9 acceptance requires, already pins that behaviour: the accept passes and records the decision."
    fix: "Drop the new TestCirclingVerb_Records row from card 8's Tests list and its share of card 8's tier0 estimate. Card 10's tier1 step stays as the test of an accept at full over an open BLOCKING finding."
  - id: F10
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/plan/00-overview.md:53
    summary: "Card 8 states two tier0 figures, under 0.05 seconds for TestDecide_ActionRows and under 0.1 seconds for the new rows, about 0.15 in all. The Shared Decisions sum counts card 8 as under 0.1."
    fix: "In the overview's tier0 budget decision, count card 8 as under 0.15 seconds and the sum as about 1.4 seconds, or give card 8 one figure that the overview repeats."
---

The plan carries every Decision the Goal's Takes line names (D1, D2, D3, D7, D8, D9, D10 except the Reaching Slack step, D11 and D12) and each Constraint. No card carries D4, D5 or D6 scope, and no card edits this task's board entry or files a task.
Card 4 covers every current `stopclass.Decide` site. The search `grep -rn "stopclass\.Decide(" --include=*.go internal cmd` finds 35 production sites in the eleven packages the Exports name. Each lies in a function card 4 targets, and the only test sites are `TestDecide_ActionRows` and `TestDisposition_ByKindAndLevel`, which card 4 also targets.
The order Shared Decision holds. Card 3 splits the hook and card 7 carries the reading before card 8 moves the cell. At every card state, `SpentBudgetEscalates` answers true at `full`, so lym never accepts over BLOCKING there. The tests that pin a held path at `full` take an override in card 8, except the one F4 names.
Card 3's `at_hard_cap` fallback matches who writes the record: `awaitsOperator` sets the mark only at the hard cap (`bouncer.go:1779`), and `escalateRecording` never rewrites an existing record. Card 3 carries no research step.
Cards 4 and 6 state the same rules for an unread place and a refused override, and `AllowedOverrides` is the one statement that the check, the lookup and `Decide` ask.

### [BLOCKING] Five cards change ratchet-listed files without a line budget

**Location:** `_lym/plan/03-bouncer-hooks-split.md:3`, and cards 5, 7, 8 and 13
**Issue:** `cmd/lym/filelength_test.go` lists `internal/shedadapters/bouncer.go` at 2412, `internal/landingshed/finalize.go` at 1669, `internal/loomcli/wiring.go` at 1663, `internal/sheddriver/drive.go` at 1148 and `internal/boardengine/render.go` at 1110, each its current count. `PATTERN-file-length` lets a listed file only shrink, with its entry lowered as it does, and the guard fails on growth and on a shrink below an entry. Card 3 replaces one `FullAutonomy` field and hook with two, in `bouncer.go`, `shedrecipe` and `wiring.go`. Card 13 adds the page to `renderFiles`. Card 5 widens `configChangeNotice`. Card 7 re-types `Deps.Autonomy` in `drive.go`. Card 8 deletes `autonomyKeyName` and rewords two texts in `bouncer.go`. No card names the ratchet or a budget.

### [BLOCKING] The check on a file already holding a disallowed override never refuses

**Location:** `_lym/plan/05-autonomy-cells-config.md:52`
**Issue:** `setChecked` (`configcli.go:386-399`) and `writeHubWide` (`hubwide.go:458-464`) refuse a write only through `newLoadFailure`, which returns nil when the check gave the same error before the write (`configcli.go:414-416`). A file seeded with `queue-move@full: lym` makes `CheckWrite` fail identically before and after `--set autonomy=off`, so that write is taken. Card 5's second test row then fails, and D8's refusal by the config check of a file holding a disallowed override goes uncarried.

### [MEDIUM] Cards 12 and 13 depend on cards their After does not name

**Location:** `_lym/plan/12-resolved-autonomy-table.md:31`, `_lym/plan/13-autonomy-page.md:25`
**Issue:** Card 12's `readAutonomy` needs card 7's re-signed reader, and its test needs card 8's moved `accept-held` cell. Its After chain, 9 then 3, reaches neither. Card 13's tier1 case needs card 5's per-name map and its `BeamModes` fill needs card 7's reader. Its After chain, 12 then 9 then 3, reaches neither. Card 13's Uses names only cards 1, 4 and 12's refs.

### [MEDIUM] The held-round test keeps no override where the hold is decided

**Location:** `_lym/plan/08-cells-move.md:66`
**Issue:** `TestModule_HoldsARoundTheTableHoldsAtFull` builds its hold in `HeldRound: func(string) (string, bool, error) { note, held := arbiterstop.RoundHeld(level, facts) ... }` (`held_test.go:64-66`). `Deps.Level` feeds only `holdsAt`, which asks `held-round-hold`, a row closed to overrides. Card 8's fake of `Deps.Level` therefore leaves `RoundHeld` without the override, and the test's hold is lost once `accept-held` reads `orch` at `full`.

### [MEDIUM] Two package docs keep saying the accept is held at full

**Location:** `_lym/plan/08-cells-move.md:3`
**Issue:** `internal/loomcli/doc.go:167-168` reads "`circling accept` asks the settlement table's accept-held row and refuses where its verdict is `held`. That verdict holds at `full` and at a level that does not read." `internal/sheddriver/doc.go:42` reads "where the settlement table holds an accept at the run's level, at full autonomy or a level that does not read". Card 8 makes both false, and no card edits either file.

### [MEDIUM] Two overview sentences still say role rules name levels

**Location:** `_lym/plan/15-glossary-docs-pattern.md:26`
**Issue:** `docs/overview.md:2452` and `:2517` say a role rule that leaves a step to the operator names the levels it holds at. Card 14 changes every such rule to name a row, and card 15's list of overview rewrites names neither sentence.

### [LOW] role-beams.md's cancel step gets no row

**Location:** `_lym/plan/14-prose-names-rows.md:33`
**Issue:** The level-named step at `contracts/orchrole/role-beams.md:90` is a `lym batten cancel --remove`, which the `cancel` row covers. Card 14 lists only `project-or-wide` and `end-review` for role-beams.md, and that file's `end-review` steps at lines 63-64 and 79-81 name no level.

### [LOW] The new set-autonomy text places the override key in run_settings

**Location:** `_lym/plan/05-autonomy-cells-config.md:61`
**Issue:** "set %s or %s, in a worktree's beam.yaml or a task's `run_settings`", filled with `beam.autonomy` and `beam.autonomy_cells`, tells the reader that the override key can be set in `run_settings`. The same card's Guard category refuses it there, and D8 reads the key only from beam and prime files.

### [LOW] Card 8's new Records row repeats card 10's tier1 step

**Location:** `_lym/plan/08-cells-move.md:67`
**Issue:** The new `TestCirclingVerb_Records` row and card 10's last `TestWiring_SeamsReadConfigAndRecordsOverAPairHub` step pin one behaviour, an accept at `full` over an open BLOCKING finding with no override passing and recording the decision. The tier1 step is the one D2/D9 acceptance asks for.

### [NIT] Card 8's tier0 estimate differs from the overview's sum

**Location:** `_lym/plan/00-overview.md:53`
**Issue:** Card 8 gives under 0.05 seconds for its `TestDecide_ActionRows` rows and under 0.1 seconds for its new rows. The overview counts card 8 as under 0.1. The total stays far inside the 60-second budget.

## Rejected

- guard-reach's note that the bare `lym config beam` editor path skips card 11's guard: `dispatch` refuses that path without a terminal, as card 11 states, so the bound holds.
- guard-reach's note on card 7's claim that an unread level never reaches `RoundHeld`: a read that fails between `holdsAt` and `heldRoundReading` narrows to `held`, the safe side, and the lens raised no finding on it.
