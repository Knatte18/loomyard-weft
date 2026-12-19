---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The matcher and the realistic reason are as proposed, but the proposed wantErrText of namespaces passes on the injected error alone, so both layer rows pin restore namespaces on this machine, which only the way forward says."
  - id: F2
    disposition: fixed-differently
    reason: "The skip in confineTaskStart is as proposed, but the sentence that skipUnenforced still skips a start going on without a layer is dropped: under required: true no start does, so card 2 deletes it, and the tier2 approveTenter skip, which covered landlock alone, now covers every missing layer."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer report

`lym loom validate-plan` answered `ok` after the last edit.
The round changed plan cards alone, so no test ran and nothing was red-checked.

## Facts the fixes rest on

- F1, F2: the v0.16.0 module is not in this machine's module cache.
  The refusal line and the reason texts were read in the v0.13.1 module, and the refusal line also in the tenter checkout's `cli/command.go`.
- F2, named unverified by the review: `brokerHub.approveTenter` (`internal/creelcli/smoke_broker_test.go`) approves a fitted copy of the shipped policy and skipped only on `landlock: missing`.
- F4, named unverified by the review: a tent setting reaches a line only through `Confinement.Env` in a tenter wrap, which would change `launch-cmd`.
  This was reasoned from the plan and not run.

## What changed

- F1, card 3: `requiredLayerLine` takes the list up to tenter's fixed tail, the bullet and the file it goes in say so, the required-layer row's reason holds `;` inside its parentheses, and both layer rows pin the way forward's words.
- F2, card 2: `confineTaskStart` skips on the required-layer refusal; `skipUnenforced` is deleted and its calling tests are listed under Edit; `brokerHub.approveTenter` skips on any missing layer.
- F3, cards 2 to 6: the cards edit `internal/shuttleengine/doc.go`, `ForAgent`'s doc comment, `docs/typescript-hub.md`, `PATTERN-sole-parsers`, `PATTERN-tent-exits` and the package tree entry of `docs/overview.md`.
- F4, card 4: the `SwitchOffInATypeScriptHubCarriesNoTentSetting` row is cut, and so is the card's Edit entry for the test that held it.
- F5, card 4: the sentence on `hubgeom.sessionEnv` says it warns.
- F6, cards 1 to 6: the new code of `internal/langtable` and `internal/tenting` has a named file.
- F7, cards 2 and 4: a dir outside the cache root panics, and card 4 no longer says the start refuses it.
- F8, card 1: the two parse rows are dropped and the estimate lowered.
- F9, card 2: the reason the three policy readers stay valid is corrected.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal, MEDIUM, the layer rows' `wantErrText` passed with no layer named: fixed.
- fix-affected-set, MEDIUM, `TestAgentPolicy_ABashOnASocketReadsNoStartupFileOfTheUser` was missing from card 2's Edit list: fixed.
- fix-affected-set, LOW, the `internal/tenting/` tree entry of `docs/overview.md` kept its Go-cache sentence: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
