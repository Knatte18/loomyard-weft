---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

Each finding is its own commit.

- F1: `internal/gatecli/tierrun.go` merged the two `needsPrebuiltLym` doc lines into one and dropped the `runInvocations` line; the file is back at 1089 lines.
- F2: `internal/loomcli/wiring.go` dropped `var hubLanguage`, its assignment, and set `HubLanguage: gateCfg.Language().Name`; the third line came from merging the two-line gate.yaml comment into one under 120 characters; the file is back at 1668 lines.
  `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes.
- F3: `contracts/specs/loom-parts-spec.md` `handle-malformed` row now names the go plan kind, the hub's language row and the absent language.
- F4: `TestValidatePartsCmd` gained a `hubLanguage` field and two cases: a Go file unit refused with no hub language, and passing under `python`.
  Red-check: with `validate.go` passing `""` instead of `c.env.HubLanguage`, `TestValidatePartsCmd/AGoFileUnitPassesUnderAHubLanguageOfNoGoPlanKind` failed; restored, `git diff` is empty.
  The case drives the verb's use of `c.env.HubLanguage`; the gate.yaml-to-`wire` step is covered by no test.
- F5: `validate-parts` passes `c.env.HubLanguage` and no longer loads gate.yaml; `errors` and `gateslot` stay imported, as other code in the file uses them.
- F6: deleted the duplicate `TestCheck` row.

`lym gate test` over `./internal/loomcli`, `./internal/partsparser` and `./internal/gatecli` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW: the F4 case sets `c.env.HubLanguage` directly, so nothing tests the gate.yaml-to-`wire` path.
  Disposition: deferred, since the review's fix named the verb-level case and covering `wire` needs a test driving the whole `wire` function.

## Disputed

None.

## Deferred

- The fix-proposal LOW above: a test that writes gate.yaml and drives `wire` to `Env.HubLanguage` would close it; no finding of the review requires it.

## Rulings

None.
