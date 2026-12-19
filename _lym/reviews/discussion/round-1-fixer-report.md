---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Took the fix's second branch: the batch and narrowed-gate cases become rows and their flows leave D6 and its criterion, so items (1) and (4), which concern the batch flow's member entry and end state, have nothing left to apply to. Item (3) is done: the local-landing flow builds its Deps in newLandingDeps (broadrig_test.go, new) from production values. The self-check added Shuttle as a tmuxrec.IdleSession runner, since mergeresolve.New refuses a nil Shuttle. The unverified part is that each unexported loomcli helper the local path calls (LandLocally, ParentOwner, HandOver) makes exported calls a closure can repeat. D6 now gives one rule for a helper that makes none."
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Raise trigger widened from the first card adding flows, rig tests or a cap test to the first card adding any top-level test of the package, a row card's table test included, since D9 orders the row cards first and their new table tests raise the count too (pattern/PATTERN-test-speed.md:416, :424)."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The premise holds, but the review's example is wrong: weftAnchorStop and upstreamAnchorStop already take their choice from fabriccore (internal/fabricengine/anchorstop.go:71-73, :150). A survey of fabricengine's non-test files found the engine rules that only a tier1 flow holds, and D3 now lists them by file. Rules no test reaches today, and refscanner.go, stay where they are, which keeps to D1's bound of rules held only by a broad flow."
  - id: F8
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The landingshed part is fixed as proposed. The gitrepo premise is false for the classifiers: pushretry_test.go tests only retryablePushRefusal, and no gitrepo test calls mapPlainPushError, leasedPushError or lastLineHolding. Dropping them would have left them with no rows, so D3 instead says they get tier0 rows where they are, without a move."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The field is latest.git_calls, not latest.counts.git_calls: latestCost embeds testcost.Cost, which embeds Counts with no JSON tag, so git_calls sits directly under latest (internal/gatecli/report.go:501-505, internal/testcost/testcost.go:100-104). The pass-only rule is pinned by checkCosts (internal/gatecli/ratchet.go:229), which D8 cites beside packageCostRow."
  - id: F13
    disposition: fixed
---

# Round 1 fixer-report — discussion

F3 and F9 are `decision`-class and went to the parent; this report leaves them out.

## Changes

- F1, fixed differently:
  - D6's `landingshed` bullet now holds one flow, the local landing, over `newLandingDeps` in `internal/landingshed/broadrig_test.go` (new).
  - That builder fills the seams `NewFinalize` and its resolver require with production values. `Queue` and `MemberDeps` stay nil.
  - Other seams are closures over the exported calls `loomcli`'s helpers make, and one rule covers a helper that makes none.
  - The batch and narrowed-gate cases are rows, and their wiring tests stay.
  - D6's rationale now states the reachability facts.
  - The batch-flow bullet of Auto-mode assumptions is deleted, and the D6 criterion now names the flow's builder.
  - The gate's `discussion-section-missing` finding required the section to stay, so it now holds one line: the design's choices are the writer's picks, listed in the support log's question ledger.
- F2: `fakePRSessions` is dropped from D4's kept fakes.
  - D4's rationale now rests on `ghrec`'s one recording, `prSessionWorld` over `tmuxrec`, and `fakeFixerSeats`' bound: no `seatengine` test runs a seat over `tmuxrec`.
  - D11 marks the `fakePRSessions` row done.
  - The support log's GitHub-or-LLM rejected alternative is corrected.
- F4: D7 adds `internal/gitrepo/builderbudget_test.go` (new) and drops the false reason.
  - The D7 criterion names `gitrepo`'s cap.
  - The support log's rejected gitrepo cap bullet is deleted, and Q5 is updated.
- F5, fixed differently: D8 states the test-count raise. Any card that adds a top-level test triggers it.
  - The raise drops the cost baselines, and the figures come from the latest cost.
  - D8's rationale is updated to match.
- F6: D9's description sentence and its criterion now take the stderr line.
- F7, fixed differently: D3's `fabricengine` bullet lists the rules that move by file. The support log's rejected second pass says these moves are not that pass.
- F8: D11 gets a third row state, and its criterion matches.
- F10, fixed differently: D2's queue family and the stay rule are fixed as proposed. D3's `gitrepo` bullet gives the classifiers tier0 rows in place.
- F11: D4's last sentence is fixed. D3's `gitrepo` bullet states the stderr-row rule, under `fabric-batten.md`'s row and its recorded-source requirement.
- F12, fixed differently: D8 reads `latest.git_calls` of the tier 1 row. It states the pass-only rule, with an exit for a package that fails again, and cites both pins.
- F13: the Notes bullet drops `verifygate_integration_test.go`.
- Support log: a Round 1 entry under Review rounds.

No test was added or changed: the target is the decision record and support log, so there was nothing to red-check.

## Self-check

- fix-consistency, MEDIUM: D6's kept batch and narrowed-gate tests had no cover in D4, D7, the D4 and D5 criteria or D11. Fixed: D4 and D7 keep a test of wiring no flow reaches, and the criteria and D11 name kept wiring tests.
- fix-consistency, LOW: D8's rationale expected a cost finding. Fixed.
- fix-consistency, LOW: D2's queue bullet still listed batch take. Fixed: the bullet now reads as the choices Finalize still decides inline, among those listed.
- fix-consistency, LOW: D3's fabricengine moves sat against the rejected second pass. Fixed in the support log.
- fix-consistency, LOW: the support log had no round entry. Fixed with the Round 1 entry. The Turn 3 bullet is history and stays.
- fix-way-forward, MEDIUM: the two fallbacks for an unexported-helper seam conflicted. Fixed: one rule now covers it, naming `LandLocally`, `ParentOwner` and `HandOver`.
- fix-way-forward, LOW: D8's rerun had no exit. Fixed.
- fix-claims, BLOCKING: the required-seam list left out `Shuttle` and the resolver's paths. Fixed: they are added, with `Shuttle` as a `tmuxrec.IdleSession` runner (`internal/testkit/tmuxrec/session.go:203-216`).
- fix-claims, MEDIUM: the classifiers have no tier0 rows. Fixed: D3 gives them rows (see F10).
- fix-claims, LOW: `envkit.LandingDeps` also fills `MemberDeps`. Fixed: the text now says "in production".
- fix-proposal, MEDIUM: row cards raise the count too. Fixed (see F5).
- fix-proposal, LOW: D8's rationale. Merged with the fix-consistency finding of the same kind, and fixed.
- fix-proposal, LOW: the stderr-row rule did not state what `fabric-batten.md`'s row requires. Fixed: D3 states the recorded-source requirement.

No fork created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round.
