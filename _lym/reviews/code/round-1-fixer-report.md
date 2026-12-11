---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed change ran the placement check for every non-strand sender judged untented while the hub's switch reads on or fails. The self-check showed that refuses an untented orch's program claim when no identity record binds its pane, which the design keeps posting. The check now runs only when reed's state finds the sender in no strand pane, which is the stripped-entry case; the proposed row is added unchanged."
  - id: F2
    disposition: fixed
    reason: "Package doc and change description now say the refusal covers every verb but deliver, confirm and the broker's."
  - id: F3
    disposition: fixed
    reason: "The no-record way forward now names removing the strand and adding it anew."
---

# Fixer-report, round 1

## Changes

Commits `3eb61fa6a` and `b5f3cefef` on the worktree; the change description at `_lym/landing/summary.md` is edited and passes `lym loom validate-description`.

- F1, `internal/creelengine/server.go`: new `daemon.placementChecked(peer, sender, strands, strandsErr)` decides whether `resolve` runs the placement check.
  It selects a tented sender, and a program or EXTERNAL sender judged untented that `paneOfPeer` finds in no strand pane while `HubTenting` reads on or fails.
  Fixed differently from the proposal: the proposal had no pane condition, and an untented orch in its own pane without an identity record would then be refused.
  The refusal texts no longer say the caller "runs inside a tent", since the check now reaches an untented-judged sender.
  `internal/creelengine/tenting.go` (`HubTenting` doc), `internal/creelcli/doc.go` and the change description say the same.
- F1 test: two rows in `TestDaemon_TentedSenderMail` (`internal/creelengine/tenting_test.go`).
  `GuardsTheGoal_AProgramClaimFromAPaneReedsStateNoLongerListsIsRefused` is the proposed row.
  `AnUntentedOrchsProgramClaimWithNoIdentityRecordIsDelivered` pins the bound.
- F2, `internal/creelengine/doc.go` and the change description: the refusal covers every verb but deliver, confirm and the broker's, own inbox reads included.
- F3, `internal/creelengine/identity.go`: the `len(names) == 0` way forward reads "remove %s and add it anew, since only the add writes its record".
  The asserted fragment "no strand identity record binds that pane" is unchanged.
  The exact command a tented agent runs to remove a strand stays unnamed, as the finding left it unverified.
- F1 premise, unverified in the finding: whether tenter always gives a tent its own network namespace.
  The fix does not rely on it.

Red-checks, both through `lym gate test` on `./internal/creelengine` with `-run TestDaemon_TentedSenderMail`:

- `GuardsTheGoal_AProgramClaimFromAPaneReedsStateNoLongerListsIsRefused`: with `placementChecked` returning false for every non-strand sender, the row failed; restored.
- `AnUntentedOrchsProgramClaimWithNoIdentityRecordIsDelivered`: with the pane guard disabled in `placementChecked`, the row failed with a refusal; restored.
  `git diff` was empty after each restore.

## Self-check

- fix-code-correctness, LOW: an untented orch strand's program claim is refused when no record binds its pane, contradicting the design that keeps unrecorded untented strands posting. Fixed differently from the review's proposal, as under F1 above.
- fix-code-consistency, LOW: `internal/creelcli/doc.go` says only a tented sender is placed. Fixed.
- fix-code-consistency, LOW: the `HubTenting` seam doc names no second consumer. Fixed.
- fix-proposal, MEDIUM: the same refusal of an untented orch without a record, found through the F1 proposal. Fixed, same change.
- fix-proposal, LOW: an operator shell whose ancestry reaches a pane the records still bind after reed's state dropped it is now refused while tenting is on. A consequence the review asked for; accepted, not changed.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
