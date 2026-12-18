---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report — round 1

## Changes

- **F1** (commit `relayengine: fix F1`):
  `settledStop` drops a decided round for `KindRunWatch` halt lines only (`internal/relayengine/settled.go`).
  The row `EscalationWhoseRoundIsDecidedIsDropped` in `internal/relayengine/relayer_test.go` is now `EscalationWhoseRoundIsDecidedGoesOut` and expects a forward.
  The `settledStop` doc, `internal/relayengine/doc.go`, `docs/overview.md`, the `RunStatus.EscalationDecided` field doc and the `DecidedEscalation` doc name the halt line alone and claim no resume.
  The change description (`_lym/landing/summary.md`) states the narrowed drop; `lym loom validate-description` answers ok.
- **F2** (commit `beamcli: fix F2`):
  new `TestPairRunState_ReadsWhetherTheEscalatedRoundOfAnAwaitingBouncerHoldsADecision` in `internal/beamcli/dobbyrelay_test.go`, tier 1, over one hub with a pair per row.
  Rows: decision on file, no decision file, malformed decision file, run not awaiting with a decision on file.
  The finding proposed two rows, deletion of the decision file and its assertion.
  The fix makes four, because the malformed and not-awaiting rows pin the gate and the F3 contract through the same wiring.
  The fixture builds a pair with `hubforge.AddPair` and writes the status and round files at the paths `pairRunState` reads.
- **F3** (commits `beamcli: fix F3`, two):
  `pairRunState` returns `reading, true, nil` when the Bouncer-row or decision read fails, with `EscalationDecided` false, and its doc says so.
  The failure logs through a `logger.EpisodeSet` keyed by slug, so a file that stays malformed warns once and recovers at Info.
  The finding named `logger.Warn` on every failure; the episode set is the repository's way to log a repeating failure.
  The change description names the undecided reading in place of the sentence the finding named.

Red-checks:
- `TestRelay_DropsAForwardWhoseRunLeftItsStop` (tier 0): with the `item.Kind == KindRunWatch` term removed from `settledStop`, the run failed 2 of 13 tests; restored, the diff was empty.
- `TestPairRunState_ReadsWhetherTheEscalatedRoundOfAnAwaitingBouncerHoldsADecision` (tier 1): with the awaiting gate in `pairRunState` replaced by `if false`, the `running` subtest and its parent failed; restored, the diff was empty.
  The `malformed` row was not red-checked separately.

Gate: `lym gate test --guards` over `internal/relayengine`, `internal/beamcli` and `internal/shedadapters` passed, and again over `internal/beamcli` after the episode change.
`lym loom lint-comments --base HEAD` answers ok.
`_lym/landing/summary.md` is edited in the working tree and not committed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, LOW: a late original escalation post for an already decided round now goes out like the hand-back notice, since the stamp cannot tell them apart. Disputed, ground `every fix worse`.
- fix-proposal, LOW: a persistently malformed decision file warns on every state read. Fixed as proposed with my own change: an episode set keyed by slug.

## Disputed

- fix-proposal LOW (late original escalation post): ground `every fix worse`.
  A post and a hand-back notice carry the same stamp class and halt key (`internal/relayengine/settled.go:74-77`),
  so any condition that drops the late post drops the hand-back too, which is the defect F1 names.
  The only way to tell them apart is a new stamp field, which redesigns the stamp beyond this finding's site.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
