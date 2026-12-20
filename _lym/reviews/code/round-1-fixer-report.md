---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed way forward names lym fabric reconcile, which cannot restore the prime's records sibling: that sibling is the records repository itself (internal/fabricengine/worktreelist.go:136-142), and reconcile reports it as a missing weft repo to restore or re-clone (internal/fabriccore/reconcile.go:377-385). The text names a check, a restore and a re-clone instead."
  - id: F4
    disposition: fixed-differently
    reason: "A directory-exists test still accepts an outside main worktree whose base name matches a hub child. The fix requires the main worktree to be the same file as the hub child of that name. The claimants are named as proposed."
---

## Changes

- **F1**: `TestListHubs` asserts the current no-prime text.
  Red-checked by breaking the way-forward text in `primeofhub.go`: `TestListHubs` ran and failed.
- **F3**: the zero-prime and read-hub errors of `PrimeOfHub` carry their own way forward.
  `refuseWithoutPrime` is removed, and both viewcli call sites pass the error on.
- **F4** (fixed differently): the new `mainWorktreeInHub` counts an answer only when the main worktree is a child of the hub.
  The two-prime error names each prime with the worktrees that name it.
  No test was added for it.
- **Self-check fixes**: the zero-prime text now states that no worktree names a prime inside the hub, and says what to check before a restore or re-clone.
  The `hubgeom` package doc states the in-hub rule.
  `lym machine setup`'s unchecked-hub warning drops its `way forward:` label, which doubled the refusal's own.
  The change description matches the code.
  Red-checked: `TestListHubs` and `TestReport/AHubWhoseConfigDoesNotLoadIsReportedAndTheOtherGoesOn` both ran and failed with their texts broken.

The guard gate and the tier1 run of `internal/hubgeom`, `internal/viewcli` and `internal/machinesetup` passed on the committed text.

## Self-check

- fix-code-correctness, LOW, zero-prime error states the wrong cause for an outside main worktree: fixed (merged with the two below).
- fix-code-consistency, LOW, same zero-prime text: fixed.
- fix-proposal, LOW, the zero-prime way forward advises a re-clone for causes it does not address: fixed.
- fix-code-consistency, MEDIUM, the change description contradicts the fixed code: fixed.
  The `Blast radius` line stays `hubgeom`, since the validator accepts one word.
- fix-code-consistency, LOW, the machine setup warning doubles the way forward: fixed.
- fix-code-consistency, LOW, the package doc omits the in-hub rule: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
