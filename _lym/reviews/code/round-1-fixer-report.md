---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed bullet leaves out TestGateRedFirst_Dotnet, which carries //lym:only upkeep and goes through the reshaped probe (internal/gatecli/redfirstdotnet_integration_test.go:35-44), so the bullet and its -run pattern name it too. The bullet also says the -v after run passed these tests."
  - id: F4
    disposition: fixed
---

# Fixer report, round 1

## Changes

`_lym/landing/summary.md` (a run record, not committed by this round):

- F1: the older CPU line is replaced by a table row for the two compared runs (211.5 s, 145.8 s), and the after run's `package_costs` figure is stated.
  The `## To check` bullet no longer guesses at a quieter machine.
- F2: rows for `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and `TestGateTest_FailureAndObserverFlows`, from the saved `-v` outputs.
- F3 (fixed differently): a `## To check` bullet names the .NET tests the verify run left out, with the call that runs them.

`internal/gatecli/dotnetfixture_integration_test.go`:

- F4: the `dotnetProbe` comment no longer counts the dotnet starts. Committed as 66cdf69a5.

No test or assertion was added or changed, so no red check applies.

`lym gate test --guards ./internal/gatecli` passed before the commit.
`lym gate test --tier 1 ./internal/gatecli` with the bullet's `-run` pattern discovered 7, passed 7, skipped 0.
`lym loom validate-description` reports ok after the last edit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the unrun-test bullet misses `TestGateRedFirst_Dotnet`: fixed as proposed.
- fix-proposal, LOW, the `TestGateTest_FailureAndObserverFlows` row compares unlike test bodies: fixed with the reviewer's row kept and a sentence under the table that says what the after run of that test also covers.
- fix-proposal, LOW, the unrun-test bullet reads as if the tests never ran: fixed as proposed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
