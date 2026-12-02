# The dry fast-lane notice names the runs going and what waits

The dobby posts its dry notice for a fast-lane project the moment the project's last startable member starts,
so the orch can propose the next one while it runs.
The old line, `<project>: the fast-lane project has no released task that can start before another entry is done`,
read as a lane with nothing going.

The notice now names what the lane holds:

```
gate-farm: farm-run-shell-locale runs; farm-tmux-rest-diagnose waits on farm-run-shell-locale; no other released task can start; way forward: propose the next task to the operator
```

- The member tasks with a run going come first, as `<slug> runs` or `<a>, <b> run`.
  A run going is the same as the fast-lane ordering uses: a listed run not done whose entry has not ended, or a pass in flight.
- Each released member held by its dependencies follows as `<slug> waits on <pending dependencies>`.
- A project with neither reads `<project>: no task of it runs or is released`.

## Design decisions

- The dependencies a waiting task names are all its pending ones, not only the member runs going:
  a task can wait on an entry outside the lane, and the notice should not hide it.
- The run-going check moved into one per-slug helper, `runGoing`, which both the lane ordering and the notice use.
- The dry episode rule is unchanged: one notice per episode, so the line names what holds at the moment the lane runs dry.

## Tests

`TestStartReady_DryFastLane` pins the new line for a lane whose only task waits,
and for a lane with one member running and another waiting on it.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
