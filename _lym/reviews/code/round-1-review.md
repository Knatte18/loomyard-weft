---
verdict: APPROVED
---

The diff makes the change the board entry's Idea asks for.
`dryLaneLine` (`internal/dobbyengine/starts.go:351`) names the member tasks with a run going, then each released member held by its dependencies with every entry it waits on, and ends with the Idea's tail `no other released task can start; way forward: propose the next task to the operator`.
The run-going rule moved unchanged into the per-slug `runGoing`, which both the lane ordering and the notice use, so the lane ordering's answer is the same as before.
`TestStartReady_FastLane` still pins that ordering through both the listed-run and the in-flight branches.
`internal/dobbyengine/doc.go` and `docs/overview.md` describe the new wording, and no other reader of the old line remains.
The changed assertion in `TestStartReady_DryFastLane` is still an exact equality on the whole notice slice, and its third tick still runs a project whose last startable task runs, so nothing is loosened.

Focus answers:

- The notice names the member run going and the waiting released tasks, and keeps the way forward.
- With no run going, the line opens on the waiters.
  With no waiter, it reads `<slug> runs; no other released task can start`.
  With neither, it reads `no task of it runs or is released`: a dry lane reaches that case only with no released member and no run going, since every released member of a dry lane is held by its dependencies and so is listed.
  Several runs join as `<a>, <b> run`, and runs and waiters both follow the board's task order, so the line is deterministic.
- The diff changes only the notice, its lookup, the two docs and the test.
- The test names still hold, and the diff adds no new test.

## Rejected

- code-correctness NIT, a task named both as going and as waiting (`internal/dobbyengine/starts.go:353-369`): a plan-ahead first pass in flight whose `PlanAhead` turns false while a dependency is pending runs and waits on that dependency at once, so both clauses are true, and the line misstates nothing.
