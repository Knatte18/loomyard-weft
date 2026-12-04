---
verdict: APPROVED
findings:
  - id: F3
    carries: F3
    severity: LOW
    class: design
    location: _lym/plan/09-autonomy-table-pattern.md:26
    summary: "Card 9's widened match rules close most of F3, but the bound it has the background file state is too narrow: it leaves to review only a comparison of two level-typed variables, or of a package-local constant with an operand not named for a level, while the rules also pass a package-local constant compared with an operand that is named for a level, and a level string literal compared with an operand that is not."
    fix: "In card 9's Intent, reword the bound the background file states (the sentence opening \"It states the bound of that test\" and the line after it) to: a comparison of two level-typed variables, of any constant other than the level constants the first match form lists, whatever the other operand is called, or of a level string literal with an operand not named for a level, is held by review. Change no match rule and no target."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: open
    answer: "The wider name list is accepted, and a grep of production level comparisons found them all in sites cards 1, 4, 5 and 8 change. The stated bound still omits two forms the match rules pass: a package-local constant beside a level-named operand, and a level literal beside an operand not named for a level."
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
---

### [LOW] Card 9's stated scan bound omits forms its match rules pass

**Location:** `_lym/plan/09-autonomy-table-pattern.md:26`

**Issue:** The first match form catches a comparison only when an operand or case expression names one of the level constants of `stopclass`, `beamsetting` or `dobbyengine`.
The second catches only a string literal beside a conversion or an operand named for a level.
So `level == localFull`, where `localFull` is a constant of the comparing package, matches neither,
and the bound's wording, "a package-local constant with an operand not named for a level", reads as if the scan caught it.
`root.Value == "full"` matches neither as well, since `Value` names no level, and the bound does not mention a literal.
`PATTERN-autonomy-table` is declared as held by a test, so its background file's bound is what tells a reviewer which branches to read by hand.

## Rejected

The items below are not findings of this round: it is incremental, and each sits on text the round-1 fixes did not change.
They are listed so the run's parent can see them.

- `_lym/plan/07-role-renders-table.md:53`: the decision record gives the orch at `full` a motif task from a note that needs a Discussion (D3's motif row and both added entries on it).
  `contracts/orchrole/role-autonomy.md:205` still says such a note "waits for the operator's call", card 7 keeps the steps of Releasing every other note,
  and no card removes that line or says how the orch makes the motif task.
  This is the most consequential item here: an orch following the role file at `full` would keep leaving these notes to the operator.
- `_lym/plan/07-role-renders-table.md:52`: card 7 drops the `### Triage of bug notes` section that card 8 then says it moves into `role-triage.md`.
  The section holds the re-read for `outsider_text` between merge and promote, which card 8's summary of the new file does not name.
- `_lym/plan/06-triage-cadence-keys.md:53`: `checkTaskSetting` is to refuse an empty item in beam.triage_types,
  while line 75 has `TestLookupTriage` read `bug, enhancement,` as two types through `LookupTriage`, which reads every value through that check.
- `_lym/plan/06-triage-cadence-keys.md`: `internal/hubgeom#readTaskSettings` is no target.
  Its literal for a chain that does not build (`internal/hubgeom/beammodes.go:133`) names each unread cell, so the two new cells would not show as unread.
- `_lym/plan/08-beam-triage.md:97`: `advanceTriage` holds only covered notes outside the seen set, and the `seen` and `due_listed` keys of an older record survive.
  Those notes are then listed and can come due after the upgrade, while D8 has the first tick hold every covered note.
  The upgrade row at line 143 seeds no `seen` slug.
- `_lym/plan/08-beam-triage.md:159`: the rewrite of `TestHubIntakeDeps_ReadsTheBoard` does not account for today's checks of `Level()`, `EntriesCreated`, creation times,
  the unread chain of `bad-level`, the outsider mark, or the exclusion of tasks and done notes.
  Its D7 case leaves the beam's orch unrecorded, which fails `requirePosted` after `NotifyOrchAt` even without the `OrchLive` check the card adds.
- `_lym/plan/08-beam-triage.md:82`: `NotifyOrchAt` signs as the unscoped program, so a beam dobby's triage line would carry the prime dobby's sender name.
- `_lym/plan/02-autonomy-level-migration.md:61`: the new `TestEnsure_StaleWalk` fixtures take both beam files of `pair-a`, the one non-prime worktree of `staleHub`.
  The existing `unattended` local fixture then has nowhere to move, since `CarryAutonomyFull` passes over the prime's local file.
- `_lym/plan/07-role-renders-table.md:65` and `_lym/plan/09-autonomy-table-pattern.md:29`: both new tests read files outside their package, and neither card names `//lym:guard`
  (or `//lym:watch` for the overview test), which `PATTERN-test-speed`'s background asks for.
- Text naming a retired level that no card's Intent rewords: `internal/slackcli/cli.go:101` (`orchAutonomous` doc), `internal/stopclass/stopclass.go:93` (`operatorCase` doc),
  the "reading false" logs at `internal/hubgeom/autonomy.go:51` and `:108` (card 1 says they change, but targets only `hubgeom#Autonomy`),
  `internal/beamcli/dobbydeps.go:147` ("stamped false") and `internal/boardengine/beammodes.go:39` ("off, on or full").
- `_lym/plan/05-dobby-sites-ask-table.md:39`: card 5 says the `TestSevereHalts_StallChase` row reads `halts` in its name since card 1, but card 1 does not target that test,
  and the row's name still ends in `UnderTrue`.
