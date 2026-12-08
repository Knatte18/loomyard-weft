# Arbiter holds a decision escalation the parent has already settled

`parent-overrides-arbiter-hold` · Task · enhancement, arbiter, loom · running · Code-Burler-Review

Imported from [issue #412](https://github.com/Knatte18/loomyard/issues/412).

A review segment escalated to the parent with cause decision, one MEDIUM finding (F1) and no BLOCKING finding. The parent had already ruled on F1 by mail to the run's fixer, and the fixer committed that ruling before the escalation was read. The parent then ran 'lym loom circling accept <slug>', which was refused: 'the run's arbiter holds the stop at Code-Bouncer (attempt 1, until <deadline>)', with the deadline about 30 minutes later. 'circling continue' is refused the same way.

The run sits idle for up to the arbiter's deadline although the parent, who outranks the arbiter for this stop, has a settled answer.

Proposal, either of:
- the parent's circling accept or continue overrides the arbiter's hold, ending the arbiter's attempt; or
- the arbiter checks first whether the findings it would judge are already settled on the branch, and hands on at once when they are.

Seen on a darn run (profile solid) under autonomy true.