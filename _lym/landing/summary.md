# A diverged branch goes to a rescue branch instead of stopping sync

A pair whose branch diverged from origin stopped its push: the pusher's pre-push check paused the run, the pusher ended,
and a pause of the run held its next start.
An amend of an already pushed commit kept every commit of a run off origin for about three hours this way.
Work that is not on origin can be lost, so nothing may stop a run's commits from reaching it.

- **A branch origin cannot take goes to a rescue branch.**
  When the run-scope origin reconcile finds a branch of the pair that origin moved past, rewound, rewrote or no longer has,
  the pusher's check pushes that branch's local tip to `rescue/<branch>/<UTC time>` on origin.
  A run origin ended without its work landing sends the tips of both its code and its records branch the same way.
  The push is a fast-forward of the rescue branch alone: the run's own branch is never forced and never moved.
- **The rescue branch stays current.**
  The check returns an error wrapping `runpusher.ErrRescueOwed`, which the pusher reads as an owed attempt.
  It waits out its interval and runs the check again, so each attempt pushes the newest tip until origin takes the branch.
  A tip rewritten again, which origin's rescue branch no longer leads to, opens a new rescue branch.
  The push ledger entry of the pair records its rescue branches, one per repository side.
- **The run is not paused, and the orchestrator is alarmed.**
  Each rescue branch the check opens posts one line naming the branch, the rescue branch and the way to settle the divergence,
  which is the reconcile's own way forward, such as the merge of origin's branch.
- **A pair's pusher no longer waits on a refusal of that kind.**
  A refused push of class `not_fast_forward`, `rewound` or `gone` holds no start of a pair's pusher, bar a beam pair's.
  The pusher starts, and its check rescues the tip.
- **A pause of the hub no longer holds a run's push.**
  A pair's pusher yields to a Bolt hold of its run alone.
  Every pusher but the board's exempts its process from the pause's hold on network calls,
  so the prime's records and the landing target are pushed under a pause of the hub too.

## Every place a pusher leaves a push unpushed

- **A diverged, rewound, rewritten or gone branch, or a run origin ended:** the tip goes to a rescue branch, as above.
- **Another stop of the pusher's check**, such as a parent branch origin moved or a branch every run shares:
  the run is paused as before, and its own branches are pushed.
- **A pause of the hub or of the run:** the push goes on.
- **A Bolt hold of the run:** the hold precedes the run's hand-over to another machine.
  The hand-over pushes the owed code tip and archives the local tips under archive tags on origin;
  a hold that lifts instead lets the pusher start again.
- **A hand-over mark naming the run:** the hand-over already pushed and archived the run's tips as above.
- **Another machine owns the run:** the check stops the push, and the catch-up hands the run over as above.
- **Another pusher holds the target's lock:** that pusher pushes it.
- **The worktree is gone:** its removal pushes the records branch alone and archives its tip under a tag on origin.
- **A refused push of another class** (authentication, an anchor change, a held-back landing):
  no push, to a rescue branch or elsewhere, can land until its way forward runs, and its record and notice stand.
- **The board's pusher under a pause of the hub:** it still yields, since the board's branch carries no run's commits.

## Design decisions

- Only the pusher's check rescues.
  The pull request record's commit and push and the pull-request step's task push still stop and pause the run on such a stop:
  their push cannot land, and the pusher keeps the run's commits on origin meanwhile.
- A failed rescue push posts no alarm, since it would repeat on every attempt.
  It is logged, and the owed entry's last failure names it, so the owed-push summary reports it.
- A rescue branch is never deleted, also not once the divergence is settled.
  The ledger forgets it once the pair is level with origin, and a later divergence opens a new one.
- A beam pair keeps its refusals: runs land on its branch, so a refusal there is a landing's, which its own way forward settles.
- The board's pusher keeps yielding to a pause of the hub.

## Merge danger

**Door:** one-way
**Blast radius:** push

The door is one-way because rescue branches and commits pushed under a pause of the hub reach origin, and a revert does not take them back.
