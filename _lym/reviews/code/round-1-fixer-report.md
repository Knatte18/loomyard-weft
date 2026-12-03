---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Added the proposed warning, and also changed two things. The warning ends in a way forward, since the overview's Warnings field is documented as naming each fault and its way forward. nextAutoPick now gives a true reason when it has no candidate, since the proposed change left the false reason \"no registered account holds a login\" in the next-pick row (internal/shuttleengine/claudeengine/accountpick.go)."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: the doc comments in `internal/boardengine/beammodes.go` and `internal/hubgeom/beammodes.go` name the hub's accounts.
- F2: `docs/overview.md` describes the hub's accounts at both sites.
  The `overview` help text in `internal/battencli/overview.go` said the same stale thing and changed with it.
- F3: `docs/reference/claude-accounts.md` describes the bare-number marker, as two sentences to stay within the line limit.
- F4 (fixed differently): `AccountOverview` warns when the listed letters map to no registered account, with a way forward.
  `nextAutoPick` reports "no registered account is one the hub's letters map to" when it has no candidate, which `lym claude account show` prints too.
  The warning is described in the `AccountOverview` doc comment, `claudeengine/doc.go`, `docs/overview.md` and the reference doc.
  The new `TestClaude_AccountOverview` row `AListMappingToNoRegisteredAccountIsAWarning` pins both texts.
- F5: the blast radius in `_lym/landing/summary.md` reads `accounts`; `lym loom validate-description` passes.
- F6: the two no-row cases of `TestClaude_ShowAccounts` are one table, with both outputs unchanged.
- F7: `lettersEngine` writes the list through `listHubLetters`.
  `engineWithAccounts` returns the board directory it configures the engine with.
- Gate repair: the warning lines in `internal/shuttleengine/claudeengine/doc.go` wrapped mid-sentence.
  They are now two sentences, one per line, and the gate on that package reported no failures after the change.

Red checks, each run on tier 0:

- `TestClaude_AccountOverview/AListMappingToNoRegisteredAccountIsAWarning` failed with the warning disabled (empty `Warnings`),
  and failed again with the new `nextAutoPick` case disabled (the old reason).
- `TestClaude_ShowAccounts/AnAccountNoListedLetterMapsToIsMarkedAsNotTheHubs` failed with the marker disabled (`[2]` read "admits a session").
- `TestClaude_ShowAccounts/AWorktreeWithNoRowAndNoSettingShowsNoRow` moved into the table unchanged and was not red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM (change description stale after F4): fixed.
- fix-proposal, LOW (`AccountOverview` doc comment claims a warning with no list set): fixed, merged with the fix-affected-set MEDIUM.
- fix-proposal, LOW (reference doc line over the length limit): fixed.
- fix-affected-set, MEDIUM (warning wording broader than the code in the doc comment, package doc and both docs): fixed by narrowing the wording to a set list.
- fix-affected-set, LOW (`lym beam status` help still says this machine's Claude accounts): fixed.

## Disputed

## Deferred

## Rulings
