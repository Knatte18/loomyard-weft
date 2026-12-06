---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1, fixed as proposed, in two commits (the second is two LOW cleanups from the self-check):

- `internal/loomcli/notifystamp_integration_test.go`: `TestGoDriverDeps_CarryTheConfiguredNetworkWait` writes the hub's gate.yaml with `scoper: python` before `wire`, then asserts `c.env.HubLanguage == "python"`.
  The reviewer's unverified fact held: the hub fixture exposes `h.Path` and the python scoper loads with `gateConfigWithTwoTiers` tiers.
- `internal/loomshed/partcheck_test.go`: `TestNewPartsGate` gains a case running `NewPartsGate` over a parts file with a Go file unit export, passing under `python` and failing under an empty language.
- `internal/shedrecipe/entries_gate_test.go`: `TestResolveGateSpec_ValidOneEntryPerVocabularyName` gains two parts rows, python and absent, that run the closure `resolveGateSpec` builds.
  The reviewer's unverified fact did not hold for `partsWriteTestEnv`'s seat fake, which never runs the gate closure.
  The rows go in the test that already runs gate closures, over the same closure `partsWriteEntry` builds, so the shedrecipe hop is covered.

Red-checks, each run through `lym gate test` and restored afterwards, with `git diff` showing only the test changes:

- `TestResolveGateSpec_ValidOneEntryPerVocabularyName/parts_under_hub_language_python` failed with `entries_gate.go` passing `""` instead of `env.HubLanguage`.
- `TestGoDriverDeps_CarryTheConfiguredNetworkWait` (tier 1) failed with `HubLanguage: gateCfg.Language().Name` removed from `wire`: `Env.HubLanguage = ""; want "python"`.
- `TestNewPartsGate` (the new case) failed with `NewPartsGate` passing `""` to `partsparser.Validate`: a `handle-malformed` finding on the `.go` file unit.

## Self-check

- fix-code-correctness, LOW: the absent-language subtest name ended in an underscore; fixed by naming the rows.
- fix-consistency, LOW: the doc comment of `TestGoDriverDeps_CarryTheConfiguredNetworkWait` omitted the new assertion; fixed.
- fix-consistency, LOW: the same subtest-name finding as above; merged and fixed.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
