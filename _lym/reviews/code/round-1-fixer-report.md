---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Both findings edit `docs/research/ts-farm-node-dist-send.md`, so they form one group and one commit, `59acbc6fa`.

- **F1, fixed as proposed.**
  Premise checked in `internal/gatecli/farm.go:161-169` (the anchor toolchain is reread once `anchorToolchainRecheck`, a minute, has passed) and `internal/gatecli/farm.go:304-306` (`DrainToolchainMoved`).
  The "reads once" line now says the listener reads its toolchain as it starts and again at most once a minute, and that a differing read drains it.
- **F2, fixed as proposed.**
  Premise checked in the sandbox hub's `_bolt/.lym/farm/listener.json`: `drain_cause` names `v22.24.0` against the provisioned `v22.23.5`, and 14:37:39Z is `lost.at`.
  The Left behind line now names the state record's drain cause and gives 15:37:39 as the time the farm was lost.

The change is docs only, so no test was added or changed and none needed a red-check.
`lym loom lint-comments --base 41f7fa28f` passed before the commit.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
  It noted similar "reads the toolchain once" wording in `docs/gate-farm.md:232` and `docs/python-hub.md:204`, outside this change set, and raised no finding.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
