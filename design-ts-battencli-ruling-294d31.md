# Decision for ts-battencli: In scope: the fixer splits HubSlots' leave-out rules (dobbyreads.go:170-203) into a pure function over the facts already read about each run (entry, state, lock, owner, parked judgment), pins them as tier0 table rows, and moves to tier0 any other hub-backed row whose assertions such a function carries. It runs no measurement call beyond the record's spent grants. The change description keeps its measured figures and states plainly that the 10 s tier1 target is not met.

`ts-battencli-ruling-294d31` · Note · enhancement

The arbiter of run ts-battencli ruled finding F4 of round 1 at Code-Bouncer on its own call, and closed the review segment on the ruling.

Ruling: In scope: the fixer splits HubSlots' leave-out rules (dobbyreads.go:170-203) into a pure function over the facts already read about each run (entry, state, lock, owner, parked judgment), pins them as tier0 table rows, and moves to tier0 any other hub-backed row whose assertions such a function carries. It runs no measurement call beyond the record's spent grants. The change description keeps its measured figures and states plainly that the 10 s tier1 target is not met.

Follow-up, which the run does not wait on: If the 10 s tier1 target is still unmet after round 2, file a new task for the rest of the fabricengine-style rewrite of internal/battencli's tier1 fixtures, with its own measurement grant.
