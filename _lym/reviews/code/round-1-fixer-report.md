---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed first doc line runs past the 120-character limit that `lym loom lint-comments` enforces, so it ends \"on top of its copied commit\" where the proposal ends \"on top of the commit it was copied at\". The meaning is the same."
---

# Round 1 fixer report

## Changes

- F1 (`internal/adoptcli/beamhub_integration_test.go`): renamed the first flow step to `AnAdoptFromABeamRefusesASlugOffTheBoardAndOneFromATaskPairNamesThePrime`.
- F2 (`internal/adoptcli/beamhub_integration_test.go`): dropped "pause entries" from the state the `TestBeamHubFlow` doc comment says later steps build on.
  The change description repeated the same list, so it has the same edit; `lym loom validate-description` passes.
- F3 (`internal/adoptcli/deploy_integration_test.go`), fixed differently: the first line of the `TestReadDeployState` doc comment now says the prime gains one commit on top of its copied commit.

F1 and F2 share a commit, and F3 has its own.
No assertion was added, changed or moved, so no test was red-checked.
`lym gate test --guards ./internal/adoptcli` passed on the committed text.

## Self-check

No fork reported a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

Two lenses noted that F3's committed line differs from the proposed one, which its disposition records.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
