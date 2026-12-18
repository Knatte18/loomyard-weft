# Let a hard-cap grant run the round after a round past the cap

`lym loom circling continue --extra-round` grants a review segment one extra round past its hard cap.
The grant raised the cap by exactly one.
Round numbers keep counting past the cap, for example in a round that reviews an amendment,
so a grant recorded at round 4 under a hard cap of 3 raised the cap to 4 and left round 4 at it.
The continue verb then refused at the hard cap and named raising `arras.plan.hard_max_bounces`,
although the grant was on record, and the Bouncer would have retired any recorded continue and escalated hard-cap again.

The grant now raises the cap to one past the later of the hard cap and the round the grant was recorded at.
`shedadapters.GrantedHardCap` computes that cap and replaces `GrantedRounds`.
Every reader of the cap goes through it: the continue verb's cap check, the Bouncer's `atHardCap` and its log-and-go-on reader.
`RecordInScopeContinue` now asks only whether a grant exists.
For a grant at the hard cap itself, the usual case, the cap comes out the same as before.

## Design decisions

- A grant carried into a later generation still raises the cap by one.
  It counts as carried when the run directory holds no escalation record at the granted round whose digest matches the grant's.
  A new generation's round numbers start afresh, so a carried round number says nothing about the current rounds.
- The help text of `circling continue`, the arbiter stencil, the arbiter's extra-round reading, the package docs and `docs/overview.md` now say the cap moves past the granted round rather than "by one".

## Tests

`TestBouncer_Escalation_RecordedDecision` gains a row: a continue over a budget escalation at round 2 under hard cap 1, in a segment holding a grant recorded at round 2, runs another round.
Before the fix it re-escalated with cause hard-cap.
`TestRecordHardCapGrant` now asserts the raised cap through `GrantedHardCap`.

## Check by hand

A run held at a review stop past its cap, as the one that showed the bug was, is not reproduced end to end here.
After landing, a `circling continue --extra-round` on such a round should record the grant and the continue in one call.

## Merge danger

**Door:** two-way
**Blast radius:** shedadapters
