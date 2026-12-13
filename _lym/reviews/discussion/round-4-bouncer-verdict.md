---
verdict: CONTINUE
rationale: "Round 4 carries five BLOCKING findings (F11 to F15), each mapped to a new key; all ten round-3 findings are reported resolved, so this is progress and not circling. F11 reaches the same harm as the round-3 reset finding but through D10's newer merge text, not the reset leaving MERGE_HEAD."
---

The verdict is `CONTINUE`: the latest round carries five BLOCKING findings, F11 to F15.
No finding is relabelled, and the review has no `## Focus departures` section to ratify.

## Why not circling

The reviewer reports F1 to F10 resolved and marks none of F11 to F15 as carrying an earlier finding.
The count fell from ten to five.
Three of the new findings come close to an earlier key, and each was weighed:

- **F11 and `brokered-reset-leaves-merge-state`.**
  This is the closest call.
  F11 names the same harm, a parent merge committed without the parent's changes after `reset --hard`.
  The keyed defect was that the brokered reset left `MERGE_HEAD` in place.
  The review reports that fixed and places the harm now in D10's description of `merge --continue`, one of four fabric rules that text drops.
  It is therefore filed as a new key.
  If the reset-then-continue harm is still open in the next round, it should be read as reopened.
- **F12 and `webster-reset-writes-code-store-from-tent`.**
  The keyed defect was the unrouted code-store write and who may ask for it.
  F12 is about the push to origin that the routed form makes, and the refusal for commits only origin holds.
- **F13, F14 and `host-operations-symlink-swap-unbounded`.**
  The keyed defect was a bound, then a policy, that did not hold the host's git to the worktree.
  F13 is about files inside the granted directories that the policy should pin read-only.
  F14 is about a reflog that an unconfined ref update opens, a path that comes from moving ref updates outside the confinement.

## Declared PATTERN entries

F12 cites `PATTERN-tent-exits` and F15 cites `PATTERN-lym-files`.
Both stay BLOCKING with their classes unchanged.
The declared changes given to this judge already word an exception for each: the host's `webster-reset` push, and the host stage dirs in `lym-host`.
No fresh reviewer has judged the record against that text, so it does not count toward convergence.
