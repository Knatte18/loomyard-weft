---
verdict: CONVERGED
rationale: "Round 1 carries one finding, F1, MEDIUM and class decision; the gating class is design, so no gating finding and no BLOCKING finding remains. No focus departures and no relabels."
---

F1 is the hub's `farm: false` write on tier0 and tier1, which lies outside this diff's write surface.
It goes to the run's parent, as its fix text says, and does not gate this loop.
