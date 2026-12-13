---
round: 1
focus:
  - "Coverage against the record's site list: walk each listed site to its refusal, including sites the diff does not edit directly (loomcli/wiring.go wire and the armed verbs it serves besides run, pairteardown/cancel.go, slackcli/wiring.go, beamcli/hubstop.go, battencli/wire.go). Does any path still reach the socket inside a tent?"
  - "Refusal propagation: for callers of the new refusals (pairteardown teardown.go, reedsession.go and cancel.go, adoptcli/check.go primeReed, orchcli/remotecontrol.go and slackcli HubStrands callers, hubgeom spawn-order revival, BeamUp and BeamDown callers), is the error returned to the user with the host shell named, or swallowed, downgraded to a warning or read as 'no strands' so that a destructive or state-changing step goes on?"
  - "Ordering: does each new tent check fire before any write, push or other partial effect of its verb (loomPreRun, batten's arm, teardown, adopt, beam bring-up and down)?"
  - "Over-refusal: reedcli wireLocation now refuses for every caller. Do any verbs that must keep working inside a tent (list, status, remove, or others that take the seam) or any host-side path go through it or another changed builder?"
  - "PATTERN-strand-broker rule as worded: does it hold for every remaining reedengine.New and shuttleengine.NewRunner caller outside the seam, and does the named TestInProcessReed hold what the line says it holds?"
  - "Doc comments, package docs, refusal wording and commit message against what the code does, including the composed '<what> reaches reed's tmux server' messages."
  - "Test economy and coverage: what tests the refusals at the sites that check the tent mark themselves (loomPreRun, BeamUp and BeamDown, HubStrands)?"
---

The answer key is a decision record that holds only a Goal, with its list of sites. There is no plan.
The diff is one commit that adds `shuttleengines.InProcessReed` and routes or guards call sites through it.
