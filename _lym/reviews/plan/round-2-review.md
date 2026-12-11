---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: design
    location: "_lym/plan/07-readers-carry-the-reading.md:97"
    summary: "PATTERN-file-length: card 7's File length paragraph names only sheddriver/drive.go and loomcli/wiring.go, but the card also changes internal/beamcli/dobbydeps.go (ratchet entry 1306): it edits runAutonomyStamps.readLevel and readLevelInTick there and adds runAutonomyStamps.reading beside them. No card keeps that file at or under its entry, so the guard in cmd/lym/filelength_test.go fails at landing."
    fix: "In card 7's `File length.` paragraph, name the third file: replace the list `internal/sheddriver/drive.go` and `internal/loomcli/wiring.go` with `internal/sheddriver/drive.go`, `internal/loomcli/wiring.go` and `internal/beamcli/dobbydeps.go`. Add one sentence giving the route: `runAutonomyStamps.reading` is written in `internal/beamcli/dobbyevents.go`, beside `readLevelOrError`, a method of the same type in package beamcli (65 lines, imports added there), so `dobbydeps.go` keeps `readLevel` and `readLevelInTick` at their present length or shorter and ends at or under 1306; where it ends below 1306 the card lowers the entry in `fileLengthRatchet` to the new count. The Create glyph `plan:internal/beamcli#runAutonomyStamps.reading` names no file, so no target changes and no `lym loom validate-plan --overlay` run is needed. Unverified: the final line count of dobbydeps.go after the card, which the implementer measures with `wc -l`."
prior:
  - id: F1
    status: resolved
    answer: "Cards 3, 4, 5, 7, 8 and 13 each list `cmd/lym#fileLengthRatchet` and state keeping their ratchet file at or under its entry and lowering the entry; the one file the paragraph of card 7 still omits is raised as F11."
  - id: F2
    status: resolved
    answer: "Card 5 adds `CheckResult` to `configreg.Module`, and `setChecked` and `writeHubWide` run it after `newLoadFailure` and refuse and roll back whenever it errs; read in internal/configcli/configcli.go:386-401 and hubwide.go:449-477, this is independent of the before/after comparison in `newLoadFailure`, so a write over a beam.yaml already holding a disallowed override is refused, and an --unset of it passes once the stack holds none."
  - id: F3
    status: resolved
    answer: "Card 12 lists 7, 8 and 9 and card 13 lists 5, 7 and 12 under After; card 12's other needs (card 5's autonomyTableKeys edit, card 4's Reading) show as shared or Uses refs."
  - id: F4
    status: resolved
    answer: "Card 8 now passes the accept-held@full reading to the RoundHeld call in the test's own HeldRound closure, which internal/autonomyengine/held_test.go:64-66 shows is where the hold comes from."
  - id: F5
    status: resolved
    answer: "Card 8 lists internal/loomcli/doc.go and internal/sheddriver/doc.go under Edit and rewords both sentences; cards 3, 4 and 7 no longer list them under Uses."
  - id: F6
    status: resolved
    answer: "Card 15 names both overview sentences, lines 2452 and 2517 of docs/overview.md, and rewords them to name the row id."
  - id: F7
    status: resolved
    answer: "Card 14 maps role-beams.md line 11 to project-or-wide and line 90 to cancel, keeping end-review only where a rule names a level."
  - id: F8
    status: resolved
    answer: "Card 5's set-autonomy text now puts the override key in a beam's or the prime's beam.yaml, not in run_settings, and the overview block carries the same text."
  - id: F9
    status: resolved
    answer: "Card 8 drops the new TestCirclingVerb_Records row and says card 10's tier1 step pins the accept at full."
  - id: F10
    status: resolved
    answer: "The overview counts card 8 as under 0.15 seconds and the sum as about 1.4; the listed estimates add to that."
---

### [BLOCKING] Card 7 leaves internal/beamcli/dobbydeps.go out of its file-length budget

**Location:** `_lym/plan/07-readers-carry-the-reading.md:97`

**Issue:** `PATTERN-file-length` holds a ratchet-listed file at or under its entry, and `cmd/lym/filelength_test.go` lists `internal/beamcli/dobbydeps.go` at 1306 lines, its current count.
Card 7 targets `cmd/lym#fileLengthRatchet` and states the budget for `internal/sheddriver/drive.go` and `internal/loomcli/wiring.go` only, in a sentence that names those two as the files it changes.
It also changes `dobbydeps.go`: `runAutonomyStamps.readLevel` and `readLevelInTick` are at lines 171 and 185 of it, both are edited, and the new `runAutonomyStamps.reading`, which the card says returns the reading `readLevel` reads, goes beside them.
That adds a documented method to a file with no room, and the guard test runs only at parent-align and finalize, so the break would surface at landing.
Round 1's F1 asked each ratchet-listed file a card changes to carry a budget; this is the one file the fixer's enumeration missed.

## Rejected

- Not raised, since this round raises only BLOCKING findings on changed hunks:
  `contracts/stencils/bouncer/bouncer-fragment-decision.md:23` still says the held verdict for an accept holds at `full`, and no card edits that stencil after card 8 moves the cell.
- Not raised, same reason:
  `contracts/stencils/loom/loom-template-arbiter.md:126` names an accept over an open BLOCKING finding at `full` as one the table holds, and card 8 edits that file but names only its hard-cap section.
- Not raised, same reason:
  the comments on `awaitsOperator` in `internal/shedadapters/escalation.go:64` and `internal/shedadapters/escalationfacts.go:29` say "in a run at full autonomy", and card 3 edits both types without rewording them.
- Not raised, same reason:
  `internal/stopclass/stopclass.go:45` describes the operator-step exception as a review escalation at full autonomy, and no card edits that comment.
- Not raised, since the end state is held by cards 4 and 7:
  card 3's file-length fallback moves `escalationHeader`, `EscalationFacts` and `ReadEscalationFacts`, which already sit in `escalation.go` and `escalationfacts.go`, not `bouncer.go`, so that move cannot lower `bouncer.go`.
  The two Bouncer hook closures in `internal/loomcli/wiring.go` also take eight lines for the six-line `FullAutonomy` literal, which comment tightening alone does not offset.
- Settled without a finding:
  focus entry 3 (the After edges of cards 12 and 13 are declared or shown by a shared target or Uses ref);
  focus entry 2 (card 5's `CheckResult` route refuses a write over a stack already holding a disallowed override).
