---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The premise that no seam capability returns account windows is false: `shuttleengine.AccountKeeper.AccountOverview` (internal/shuttleengine/accountkeeper.go:87) returns each account's `Windows`, and `hubgeom.ReadAccountOverview` (internal/hubgeom/beammodes.go:362) reads it through `shuttleengines.AccountKeeper`. D3 reads the windows through that reader instead of a new capability, which would duplicate it. The defect, that D3 pointed at the concrete engine's package, is fixed."
  - id: F5
    disposition: fixed
---

# Round 2 fixer report

## Changes

- F1 (`_lym/discussion/decision-record.md`, D15 Bound and D1): a dev-mode server and a server without dev mode never share a port.
  The state file keeps the port without dev mode apart from every port a dev-mode server has bound, and a server without dev mode binds none of them.
  So an old dev-mode tab posts with a foreign Origin, which D2 refuses.
  D1's port sentence names the exception, and a D15 tier1 acceptance bullet checks the new port and the refused POST.
- F2 (D15 Bound and D1): a `/hubs` path a dev-mode server takes is marked in the state file, and a serve without `--dev` drops it.
  D1's kept-paths sentence matches, and the D15 tier0 bullet covers the drop.
  Of the two fixes the review offered, this is the first.
- F3 (D3): a hub path resolves to its prime the way `primeOfHub` in `internal/machinecli/forget.go` resolves it, and that resolver moves into `internal/hubgeom` for both callers.
  The unverified lines after `fabricengine.PrimeName` were read: the function returns `lymcwd.NamedWorktree(hub, primeName)`.
- F4 (D3, D10), fixed differently: account windows come from `hubgeom.ReadAccountOverview`, and `internal/hubview` never imports `claudeengine`.
  H4 draws one bar per window of each account the overview returns, and none when no engine keeps accounts.
  The review's proposed new seam capability was not added; the reason is in the frontmatter.
- F5 (D1, D9, D15, Acceptance):
  - The re-exec hold and the idle exit cover every action in flight, the autonomy setter and board writes included, under one lock shared with action starts.
  - D9 names `actionChildWaitBound`. Past it the request stops waiting, but the child runs on under the new `view-action` runproc role while a goroutine still waits on it, so D1's no-orphan sentence holds.
  - `lym fabric anchor`'s move of the prime waits for live `view-action` records, and the remaining window is accepted with its reason.
  - D1's second acceptance bullet covers an autonomy write in flight.
- Support log: a Round 2 entry records the changes.
- Gate finding `citation-path-missing` (decision record line 125): D3's new sentence on `claudeengine` now marks `internal/hubview` as ` (new)`, as the record's other citations of it do.

No test was added or changed, since the target is a decision record, so the red-check rule does not apply.

## Self-check

- fix-consistency, MEDIUM, the anchor wait does not cover the autonomy setter's child: fixed differently. D9 now states that the child registers nowhere and descends from no registered process, so the anchor move neither waits for it nor ends it. A role for it was not added.
- fix-consistency, LOW, no acceptance for the child bound and the anchor wait: fixed, with a new D9 tier1 acceptance bullet.
- fix-claims: no findings.
- fix-way-forward, MEDIUM, a hung child has no way forward and stalls re-exec, idle exit and anchor: fixed. The item offers an end action through `runproc.EndRecord`, and the anchor's waiting note names it. D1 names the end action.
- fix-way-forward, MEDIUM, a late outcome is lost and a second click runs again: fixed. The goroutine keeps the outcome on the item for its next refresh, and the item's actions are disabled while its child runs.
- fix-way-forward, MEDIUM, a recorded hub that fails the resolve vanishes silently: fixed. D3 lists it with the resolver's cause and drops only handed paths.
- fix-proposal, MEDIUM, an older dev port can be reused: fixed. The state file keeps every dev port, and D1 and D15 match.
- fix-proposal, MEDIUM, whether the check holds the lock while it waits: fixed. The lock is held while no action is awaited, a closing server answers new actions 409 (a status D2 swaps), and the end action is still taken.
- fix-proposal, MEDIUM, the anchor wait is unbounded and outside Scope: fixed. The waiting note gives a way forward, and Scope's In list names the anchor and runproc changes. The wait stays unbounded, like the existing wait for dobby passes.
- fix-proposal, LOW, a late refusal has nowhere to show: fixed, merged with way-forward's second finding, and D1 restores the refusal clause.
- fix-proposal, LOW, the operator's own dev hub is dropped, and a re-posted unmarked path gets marked: fixed. A path already held unmarked stays unmarked, and D15 states the drop and that `lym view open` from that hub lists it again.

## Disputed

None.

## Deferred

None.

## Rulings

None.
