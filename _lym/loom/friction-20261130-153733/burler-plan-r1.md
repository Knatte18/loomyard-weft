# Plan burler fix, round 1: a mid-round ruling turned a findings fix into a plan rewrite

The parent's ruling on F1 arrived while the other findings were being validated.
It moved most of cards 5 to 8 and 11 from the judge shape to phased `runRule` flows, so most of the round's work became redesigning those cards from the engine code (`pull.go`, `replay.go`, `bolt.go`, `hubpull.go`, `reconcile.go`), not fixing the review's findings.
The fixes of F5, F6, F10 and F15 had to be rewritten into the new flow text as well.

The self-check caught two design faults the rewrite introduced.
One was a phase lock held across the pull's warp arm, which deadlocks the reanchor on the weft write lock.
The other was the ended-set and Finalize readers still interleaving with core judges.
A ruling that recasts several cards may fit better as a fresh Plan-Write pass than as one burler round.
