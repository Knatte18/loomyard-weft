---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposal also added a namespace reading to a ref that is itself a source file, so a missing root Program.cs or setup.py stopped being reported as path-missing; a self glyph that names a source file now gets no dotted reading."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed config help wording took the `lym config` page past its 2000-byte cap (cmd/lym/clitree_test.go:424), so the help says `bar hubs of only non-python source languages`; the refusal and the template comment use the proposed wording."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Taking the other language's error for every unit broke a mixed Go card: createHandleReadings picks its path by the error's language, and Go alone names rejected bodies (internal/planglyph/alphabet.go:55). Only a dotted, slash-free unit now gets the other language's error."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, code review round 1

F5 is `decision`-class and is left to the parent.
No parent ruling on it reached this session, so F7, F8 and F11 are worded for the guard's current rule.

## Changes

- F1: a created file path of the plan's own row counts as evidence of its language (`languageMismatchFindings`).
  Red-checked: the new `TestGlyphChain_CSharp` row failed with `plan-language-mismatch` while `ownSeen` stayed false.
  The row also expects the informational `create-new-unit` finding.
- F2: `selfReadings` adds the dotted-unit readings, `checkPathMissing` skips such a ref and `selfGlyphsHold` accepts any reading.
  Red-checked: the new `TestValidate_Findings` namespace row failed with `path-missing` without the skip.
- F3: `sourceFileRow` no longer takes a member of a dotted name in the plan's own language for a source file.
  `checkHandleMalformed`, `CheckExportName` and `targetDir` apply the same rule through `namesGoFile`.
  Red-checked: `TestPlanLanguage_NamesARowByItsNameOrItsGlyphAlphabet` read `app.rs#load` as rust without it.
- F4: `nameResigns` names each arrow under every reading and keeps the first that accepts the head.
  The unverified fact holds: with the first reading only, the new `TestGlyphChain_ResignScenarios` row failed with `resign-head-mismatch`.
- F6: `internal/machinecli/setup_integration_test.go` adds `TestHubSetupNeeds_NamesEveryLanguageOfTheHub` (tier1).
  Red-checked: it failed with `["go"]` while `hubSetupNeeds` read `gate.scoper` alone.
  The package's test count baseline is raised with `lym gate baseline raise`.
- F7, F12: the refusal, template comment, config help and four comments describe all the hub's languages.
- F8: the run-limits stencil states the rule over the repository's languages.
- F9: see the disposition above.
- F10: `DescribeForeignRows` (`internal/planparser/languagemismatch.go`) words every other row in both halves of the check.
- F11, F13: overview passages and comments reworded.

Tests outside the findings, stale since commit 99412d148 made a source file be judged by its own language:

- `internal/loomcli/landingdeps_test.go`: a Go test file under a C# plan is now a test file, and a new row keeps a Go source file as none.
- `internal/landingshed/fixcap_test.go`: the same for a C# test file under the Go matcher, with a row for a C# source file.
- `internal/loomcli/validateparts_test.go`, `internal/partsparser/check_test.go`, `internal/shedrecipe/entries_gate_test.go`:
  the passing case of a Go file unit uses the hub language `none` in place of `python`, as `loom-parts-spec.md` states the rule.

The last `lym gate test --guards` and `lym gate test --tier 1` calls over the whole diff passed.

## Self-check

- fix-code-correctness, BLOCKING, a missing root source file of a dotted-unit language went unreported: fixed.
  Red-checked: the new `TestValidate_Findings` row for a missing `Program.cs` failed without the guard.
- fix-code-consistency, MEDIUM, `ResignsMember` judged a re-sign by the first reading only: fixed.
  It is true when any reading is of a kind that re-signs, which can only add a batch boundary.
  No test added.
- fix-code-consistency, LOW, the `path-missing` entry of `loom-plan-checks-spec.md` was stale: fixed.
- fix-code-consistency also listed, without a finding, callers that read a self glyph's first reading only; they are unchanged.
- fix-proposal, MEDIUM, F3 reads a root member such as `build.rs#main` in a Python or C# plan as a dotted name: disputed, see below.
- fix-proposal, MEDIUM, F9 gave a mixed Go card another language's error: fixed (the F9 disposition above).

## Disputed

No review finding is disputed.
One self-check finding is, on the ground `every fix worse`: the fix-proposal finding on F3.
The premise holds, but `build.rs#main` and the Python module member `app.rs#load` have the same shape
(`internal/planparser/reflanguage.go`, `namesDottedUnit`), and the parse reads no tree that would tell them apart.
Keeping the file reading brings F3 back.
The way forward for such a plan is to name the file on a card, which `loom-plan-spec.md` now states.

## Deferred

Nothing.

## Handed to the parent

Nothing.

## Rulings

None.
