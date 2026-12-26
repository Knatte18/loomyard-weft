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
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed condition, more than one hub language, also redirects the hub's own language away from gate.build, which is its own build there. The condition is now that the config is a view of a further language, through a new gateslot method Config.IsView."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

## Changes

- F1: a preset reuses no manual tier and no tier numbered `gateslot.BilledTier`, and lists a reused tier that no gate key lists.
  `preset`'s help and `docs/languages.md` say that a tier made manual since is left, and the run adds another.
- F2: `gate.inert_paths` and the gate scopes are not written into a hub with other languages.
- F3: a gate key that runs the lowest tier through a covering tier gets the new tier.
- F4: a deleted file, an inert file for an unjudged language, and another row's build configuration no longer make a language count.
- F6: the envelope claims only the tiers and builds, and names the keys set for the whole hub.
- F7: `languagesBeside` also reads `TestedLanguage` of each tier.
- F8: the "made no packages" way forward names the tier's build for a further language.
- F9: the no-module refusal names the hub's lowest Go tier.
- F10: the tests over every row no longer assume tier numbers, lens names or a single row with no source extension.
- F11, F12, F14: the example's tier number, the `ViewOf` docstring and the two short descriptions.
- F13: the findings text and the `NewRedFirstGate` docstring; a search found no loomshed test asserting the old words.

Each commit passed `lym gate test --guards` over its packages.

## Red checks

Each run used `lym gate test --tier 0`, bar the F9 row at tier 1, and every break was edited back.

- `TestApplyPreset` failed with the inert paths and gate scopes written again, with the covering-tier check removed,
  with the tested-language loop disabled, with the manual and billed filter removed, with `lens_set` not joined,
  and with the per-tier build dropped.
- `TestKindRegistries_CoverEveryDeclaredKind` failed with the deleted-file filter, the inert rule or the build-configuration clause disabled,
  and with a row with no source extension owning no file.
- `TestGateRedFirst/ATierDirHoldingNoGoModuleIsRefused` failed with the old way forward replaced by other words.

F8 has no test of its own.

## Self-check

- fix-proposal, MEDIUM, a second tier after the first is made manual: fixed differently.
  Reusing the manual tier would replace it whole, which F1 reports, so the help and the guide state the bound instead.
- fix-proposal, LOW, the hub's own build redirected by F8: fixed as proposed.
- fix-proposal, LOW, stale `redFirstNoMend` docstring: fixed as proposed.
- fix-code-consistency, LOW, the same docstring: fixed as proposed.
  The timeout and unjudged-stop findings keep "judged none", since such a call ends with no verdict.
- fix-code-consistency, unchecked `internal/gateslot/doc.go` text on `ViewOf`: read, and it does not limit the view to scoping.
- fix-code-correctness: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
