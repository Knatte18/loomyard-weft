---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed header says a step that needs a fresh pause record sets the live entries it reads, but the caller-rules flow calls no such helper and builds on what its earlier resumes left, so the header says instead that a step either sets the live entries it reads or builds on the record the steps before it left."
---

# Round 1 fixer report

Commit: `fba06bef7`, both findings in `internal/tendercli/cli_test.go`.

## Changes

- **F1:** each process-kind row of `TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub` installs a decoy gate before `InstallNetworkGate`.
  The decoy reads the opposite of `wantCovered`, over a record of its own.
  The finding's two unverified facts hold.
  A bare `pauserecord.Gate` with only a record path reads covered under a hub entry (`Entry.covers`, `Waiter.covering`), so the decoy needs no strand.
  The test fails with the install broken: see the red check.
- **F2 (fixed differently):** the file header no longer says each step resets the pause record state it asserts on.

## Red check

`TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub`, tier1, with `pauserecord.InstallGate(gate)` in `InstallNetworkGate` replaced by `_ = gate`:
every subtest ran and failed.
The process-kind rows failed on `GateCovered()` reading the opposite of `wantCovered`, `HubScopeIgnoresTaskSlugEntry` and `HubScopeHeldByHubEntry` included,
and the board rows failed on an empty operation list.
`gate.go` was restored, and `git diff HEAD` was then empty.

## Verification

- `lym gate test --guards ./internal/tendercli` passed; its tier0 run skipped 3 tests.
- `lym gate test --tier tier1 ./internal/tendercli` passed: 50 discovered, 50 passed, 0 skipped.
- `lym loom lint-comments` against the merge base reported nothing.

## Self-check

No fork reported a finding.

- `fix-code-correctness`: no findings.
- `fix-code-consistency`: no findings.
- `fix-proposal`: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
