---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Threaded the call's context into the probe as proposed, and also into AwaitRemoteHost: passing context.Background there, as proposed, would leave the probe unheld on the remote-refs lock path a pass takes (internal/gitrepo/remoterefslock.go). The change removed the last production caller of pauserecord.Network, which the test-only-code guard refuses, so Network is deleted and its test callers use NetworkContext."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "No not-run bullet was added: the guard step of this round's gate ran TestTierPurity_UntaggedTestsSpawnNothing and it passed, so the bullet would be false."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F2: `_lym/landing/summary.md`, `## Not covered`, names the Land row's pull.
- F3: `fetchFailure` and `fetchRunForCatchUp` return a cancelled fetch as it is.
- F4: the host probe passes the gate of the call's context, and `AwaitRemoteHost` takes a context.
  `pauserecord.Network` is deleted (fixed differently, see the frontmatter).
- F5: the pending takeover's `RunPush` carries `push.Context`.
- F6: new `internal/battencli/passgate_integration_test.go`.
- F7: no edit (fixed differently).
- F8: `RoundTrip` closes `req.Body` when the gate fails the request.
- F9: the remote-refs lock bullet of `PATTERN-gitrepo-client-boundary.md` says an admission belongs to its gate.
- F10: `TryHoldPushRound`'s doc names the carried gate.
- F11: `docs/overview.md` says the catch-up and verdict fetches make network git calls only.
- Self-check: `hostwait.Gate.Cancelled` ends a standing host wait on a cancel;
  `RoundTrip` closes the body on its other unsent path;
  the docs of `PassGate` and `gateNetworkCalls` and the change description drop the GitHub claim;
  `## Not covered` names the further unheld calls.

### Red checks

Each break was restored, and `git status` showed a clean tree afterwards.

- `TestPassNetworkGate/A_pass_run_in_process_marks_its_calls_in_flight_under_its_runs_slug`:
  with `gateNetworkCalls` not storing the carried context, it failed with no call in flight.
- `TestPassNetworkGate/A_cancel_of_a_held_catch_up_fetch_reads_as_a_cancel`:
  without the check in `fetchRunForCatchUp` it failed with an unreachable origin,
  and without the check in `fetchFailure` it failed with a local-repository error.
- `TestRunGit_AHostProbeWaitsAtTheGateTheCallsContextCarries`:
  with the probe under `context.Background()` the host wait no longer stood after the call,
  and with `gate.Cancelled` not following the context the call slept the host wait twice.

### Gates

- `lym gate test --guards` passed over the changed packages.
- `lym gate test --tier 1` passed on the final tree over the changed packages:
  2589 passed and 3 skipped on the farm, and the 3 skipped tests ran on this machine.

## Self-check

- fix-code-correctness, LOW, a cancelled held probe leaves the pass sleeping out the host wait:
  fixed with a change of my own, `hostwait.Gate.Cancelled`.
- fix-code-consistency, MEDIUM, `## Not covered` misses further unheld calls:
  fixed with a change of my own, a list that adds the default-branch fetch, the bench pairs' archive pushes and the gone pair's reconcile.
  The `Add` calls the fork named are not listed: I did not confirm that they reach origin,
  and the section opens by saying every other call on the pass's goroutine is unheld.
- fix-code-consistency, LOW, the GitHub overstatement remains in the change description and two docs: fixed as proposed.
- fix-code-consistency, LOW, `RoundTrip`'s second early return leaves the body open: fixed as proposed.
- fix-proposal, LOW, a cancel during a held probe can end as a host refusal that reads as an unreachable origin:
  fixed with a change of my own, the same one as the first line;
  checking the context after `awaitHost`, as the fork suggested, would have left the sleep.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
