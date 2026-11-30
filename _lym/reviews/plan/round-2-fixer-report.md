---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
---

## Changes

- **F16** (`_lym/plan/11-farmserve-serve.md`, `_lym/plan/00-overview.md`): fixed as proposed.
  Card 11's Intent now states the pass rule.
  A candidate that refuses the dial, or connects and then fails `farmwire.Handshake` for any reason, is closed, and the pass goes on to the next candidate.
  The reasons are `ErrProof`, logged without the token, a silence timeout, and the end of the stream.
  The pass ends at the first completed handshake.
  A pass in which no candidate completes one waits `Backoff`, and a completed handshake resets it.
  The 1 s floor applies to the redial after a lost connection.
  The separate failed-proof sentence is folded into the rule.
  The dial.go sentence now reads "while no candidate completes a handshake".
  `TestRun` gains two rows: a failing first candidate followed by a completing second in the same pass with no wait, and a lone candidate closing mid-handshake on two passes, which records 1 s and then 2 s.
  The overview's Shared Decision "a lost connection redials within a second" now says only a pass in which no candidate completes the handshake waits the backoff.
- **F17** (`_lym/plan/07-gatecli-executor-seam.md`): fixed as proposed.
  `internal/gatecli#execution.runListed` is removed from Edit.
  The Intent says the empty-scope run runs no command and keeps calling `runTier`, its production path.
  `TestExecutionRunsTheAttemptThroughTheExecutor` drives `runGreenAware` alone, with the `runListed` row dropped.
  The ImpactSummary says one execution method routes through the seam.
  Card 6 is unchanged.
- **F18** (`_lym/plan/09-farmwire-conn.md`): fixed as proposed.
  Card 9 gains an Edit label with `cmd/lym#testOnlyCodeAllowed`.
  The Intent adds the entry `internal/farmwire.Mux.Register`, with a reason naming farm-tier-run as the part that adds the first production caller and removes the entry.
  It also widens the var comment's fabric-core-only sentence to the farm parts: farm-core-connect, farm-tier-run and farm-pair-bootstrap.
  The ImpactSummary names the temporary allowlist entry.
  It remains unverified until the code exists that the guard's RTA reaches `Register` by no other route.
  The fix-proposal lens found no card that calls `Register` or converts `Mux` to an interface.

`lym loom validate-plan` reports `ok: true` with informational findings only.

## Self-check

- fix-consistency, LOW: card 9's ImpactSummary was missing a conjunction. Fixed as proposed: it now reads "to a new package, one declared-loop entry and one temporary dead-code allowlist entry".
- fix-claims, LOW: the "farm chain" wording in card 9 has no support in the run's records. Fixed as proposed: the sentence now names the farm parts farm-core-connect, farm-tier-run and farm-pair-bootstrap.
- fix-proposal: no findings.
- fix-affected-set, LOW: the same ImpactSummary conjunction as the fix-consistency finding. Merged with it and fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
