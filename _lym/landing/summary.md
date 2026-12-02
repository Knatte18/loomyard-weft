# dobbyengine: the dry fast-lane notice names runs going and what waits

The notice a fast-lane project gets when its last startable task starts read
`<project>: the fast-lane project has no released task that can start before another entry is done`.
That is by design, since the next task is proposed while the current one runs, but it reads as a lane with nothing going.
It came for `fabric-core` while `fabric-reader-first` started, and for `gate-farm` while `farm-run-shell-locale` started.

`noticeDryLanes` in `internal/dobbyengine/starts.go` now posts a line built by the new `dryLaneLine`:

```
gate-farm: farm-run-shell-locale runs; farm-tmux-rest-diagnose waits on farm-run-shell-locale; no other released task can start; way forward: propose the next task to the operator
```

- Member tasks of the project with a run going come first: `<slug> runs`, or `<a>, <b> run` for several.
- Each released member task held by dependencies follows as `<slug> waits on <pending dependencies>`.
  The pending dependencies are listed as the board reports them, so a waiter on a running task names it.
- A closing `no other released task can start` when at least one clause precedes it;
  a project with neither a run going nor a released task says `no task of it runs or is released`.
- The way forward is unchanged: the orch proposes the next task to the operator.

## Design decisions

- The notice is still posted once per dry episode, and the trigger is unchanged.
  `State.DryLanes` still keeps the noticed projects, so only the text differs.
- `projectRunGoing` and the new `dryLaneLine` share one per-slug check, `runGoing`:
  a listed run that is not done and whose entry has not ended, or a pass in flight.
  The behaviour of `projectRunGoing` is unchanged.
- The lines in `docs/overview.md` and the package documentation of `internal/dobbyengine` describe the new content.

## Tests

`TestStartReady_DryFastLane` pins the new text: the held-only case, and a project whose task runs while another waits on it.

## To check by hand

- The orch's reading of a notice that names several waiters is not exercised;
  the line grows with the number of released tasks held by dependencies.

## Merge danger

**Door:** two-way
**Blast radius:** dobbyengine
