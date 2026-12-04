---
verdict: CONTINUE
rationale: "Round-2 finding F1 (MEDIUM, relabelled from scope to design) leaves front-task-escapes-parked-project, a key open since round 1, unchanged: Parks.Of still returns no park for a front task under a parked project, against what the parent ruled in scope."
---

The latest round has one finding and no BLOCKING one.
F1 maps to `front-task-escapes-parked-project`, which the facts list as open in round 1.

I relabel F1's effective class from `scope` to `design` and leave its severity at MEDIUM.
Its own entry shows the mislabel: the parent ruled that the task's record already asks that no member of a parked
project be released or run, and `Parks.Of` is unchanged and still exempts front tasks.
An implementation that does not make a change the answer key asks for is what the rubric defines as `design`.
The reviewer's stated ground for `scope` is only that the ruling takes the finding out of `decision`.

A gating-class MEDIUM finding on a key open in an earlier round requires `CONTINUE`.

The review carries no `## Focus departures` section.
No finding cites a PATTERN entry.
