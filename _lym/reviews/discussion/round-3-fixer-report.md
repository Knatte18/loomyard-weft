---
dispositions:
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 3 fixer-report

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- **F6, fixed as proposed.**
  - D2 now states the full Content-Security-Policy every response carries:
    `default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'self'; base-uri 'none'; form-action 'self'; frame-ancestors 'none'`.
    It also says no page can frame the server's pages, and that `frame-ancestors` is named because it does not fall back to `default-src`, as in the board server's policy.
  - D15's Bound adds, beside the foreign-Origin sentence, that an old tab cannot frame the new server's pages either.
  - D2's tier0 acceptance bullet now checks every response for `frame-ancestors 'none'`.
- **F7, fixed as proposed.**
  - D9: the anchor move waits until no owner it is about to end holds a live `view-action` record.
    For a move of the prime those owners are the hub owner and each local beam's slug; for a move of a beam, the beam's slug.
    This follows `dobbyWorktrees`, and `dobbyOwner` in `internal/fabriccli/anchordeps.go`.
    The waiting note names each child's owner, and the accepted window speaks of those owners' processes.
  - Scope's In line says "anchor move" instead of the move of the prime.
  - The D9 tier1 anchor bullet adds a record under a local beam's slug.
  - D1 limits the hung-child sentence to D9 children. It adds the way forward for a hung autonomy-setter child: its process id is named wherever the hold shows.
  - D10 adds that the moved setter hands its caller that child's process id once the child starts.

## Self-check

- fix-way-forward, MEDIUM, and fix-proposal, LOW (merged): the hung autonomy child's process id showed only in a closing server's 409, never for the idle-exit hold or D15's switch. **Fixed differently** from the lenses' suggestion of a header or state-file note:
  - D1 now names the process id on the autonomy switch once the write outlasts `actionChildWaitBound`, in the closing 409, and in the waiting note of D15's switch.
  - D15's switch gains a waiting note that names each action in flight.
- fix-way-forward, LOW: the anchor note did not say where to find a beam child's item. **Fixed**: the way forward now points to the end action on that child's item in the hub view of the owner's hub.
- fix-consistency: no findings.
- fix-claims: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
