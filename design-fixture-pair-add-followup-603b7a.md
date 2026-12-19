# Make a first push's tracking-ref and upstream-config writes in process

`fixture-pair-add-followup-603b7a` · Task · enhancement, git · starting · Worktree-Create

Depends on: [`fixture-pair-add-cheap`](design-fixture-pair-add-cheap.md)

A pair add still costs 37 git processes against a bar of 24. About 18 of them belong to the two pushes: the push, its transport children, the tracking-ref write with its reflog entry, and two upstream config writes each. Getting lower would mean making the tracking-ref and upstream-config writes of a first push in process, under git's remote-refs lock protocol. That needs PATTERN-gitrepo-client-boundary to allow such writes. A run with a closed scope cannot record that pattern change, so this ruling leaves the work outside the run.

The arbiter of run fixture-pair-add-cheap left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept one pair add at 37 git processes (from 49) as a gap against the at-most-half bar of 24; the bar assumed the push fold and probe drop that F3 and F4 show cannot be built.

## Scope



The run widens PATTERN-gitrepo-client-boundary to allow the first push's tracking-ref and upstream-config writes in process, under git's ref lock protocol, and records that pattern change in its decision record.

It measures a pair add's git processes before and after, and lands only if the writes keep git's own lock and reflog behaviour.
