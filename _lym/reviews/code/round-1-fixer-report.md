---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The line names the farm server's log, not start.log: under a systemd unit the own-user server writes no start.log, only a direct spawn does (lymnet/farmserve/unitstarts.go)."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed help text says the same join after the script records a list naming an unlinked machine, which is wrong for a join that links a machine over SSH; the text limits it to a join that links no machine and says that join records nothing."
  - id: F9
    disposition: fixed-differently
    reason: "Limiting the restart to a join that names no Windows script is wrong for a revision 4 script that lags on RAM root size or farm setup, since that join restarts; the step names the machine that reads no tailnet status until the script has run."
  - id: F10
    disposition: fixed
---

## Changes

- F1: `docs/gate-farm.md`, "Settings the Windows script leaves alone", now says a set `memory` is never changed.
- F3: `pattern/PATTERN-peer-join.md` states that a WSL join awaiting the Windows script asks no machine.
- F4: `lym peer list` names the step that writes the Windows script while none feeds the status (`feedWayForward` in `internal/peercli/list.go`).
  After the self-check, `FeedWayForward` in `lymnet/peerservice/discovery.go` also covers a scheduled task that is not registered.
- F5: `lym farm watch` uses `<distro>` when a WSL session sets no distribution name.
  After the self-check, `lackingRootSteps` in `internal/peercli/start.go` does the same.
- F6: the line for no missing step in `lymnet/farmserve/peerruns.go` claims only that the join and setup scripts are in place.
- F7: an awaiting join on a machine that trusts no release key says so in `next`.
- F8: the help of `lym peer join` and `lym peer start` matches an awaiting WSL distribution.
  To stay under the help cap, the sentence on the direction of runs over SSH moved to `internal/peercli/doc.go`.
- F9: the steps for moving an earlier machine name the Windows script and which join restarts nothing.
- F10: the comments on the farm view, and `docs/overview.md`, name the missing setup step.

The fixes were gated together and then committed per finding, not one gate per commit.

## Gate repair

The verify gate then failed on `TestARelayConnectsTwoPeersThatReachOnlyIt/AnIntroductionOfABlockedMachineIsRefused`.
The cause is a race in the test's setup, not in this round's fixes:
`start` waited for alpha's and gamma's records of their links with beta, but not for beta's.
A timer beta got before it held a link sent nothing over it, so the added hub never arrived.
`start` in `lymnet/peerservice/relay_integration_test.go` now also waits for beta's two records.
No assertion changed.

Checked by delaying beta's registration of a link by 300 ms in `link.go`, a temporary edit since removed:
the blocked-machine case then failed with the gate's message before the change,
and all of `TestARelayConnectsTwoPeersThatReachOnlyIt` passed after it.

The gate then failed on `OnlyWhileTheOperatorHasItRelay`, a second race in the same setup.
A dial of beta's first round could land after gamma started listening.
The second connection replaced the first after the wake and carried what beta said before the added hub.
`start` now waits for beta's first dial round to end, through the existing `watchRounds` helper.
No assertion changed.
Traces, since removed, showed the replacement in a failing run; repeated runs of the case failed before the change.
After it, 30 runs of the whole test and then 100 runs of the case alone had no failure;
those runs exceeded the package's time budget through the repetition alone.

One reproduction run before this second change failed at a later wait, "a link to gamma through beta".
Its cause was not found, and it did not recur in the runs above.

A hub added while such a second connection opens reaches the peer only at the next minute's read.
That behaviour is older than this task and is left as it is.

`lym gate test --guards --upto 1 ./internal/peercli ./lymnet/farmserve ./lymnet/peerservice ./cmd/lym` passed on the final tree.

## Self-check

- fix-code-correctness, MEDIUM, F1 half applied: fixed.
- fix-code-correctness, MEDIUM, `join` help wrong over SSH: fixed.
- fix-code-correctness, LOW, moving steps too broad: fixed.
- fix-code-consistency, MEDIUM, F1 half applied: fixed (same as above).
- fix-code-consistency, LOW, moving steps too broad: fixed (same as above).
- fix-code-consistency, LOW, `lackingRootSteps` drops the Windows script with no distribution name: fixed.
- fix-code-consistency, LOW, peer service log names a task that may not exist: fixed.
- fix-code-consistency, LOW, `docs/overview.md` stale: fixed.
- fix-code-consistency, LOW, help sentence dropped: fixed, moved to the package doc.
- fix-proposal, MEDIUM, F1 half applied: fixed (same as above).
- fix-proposal, MEDIUM, `join` help implies the role is recorded: fixed (same as the SSH finding).
- fix-proposal, MEDIUM, `start.log` not written under a unit: fixed.
- fix-proposal, LOW, moving steps too broad: fixed (same as above).

## Disputed

## Deferred

## Handed to the parent

## Rulings
