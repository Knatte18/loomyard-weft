# Chain tasks on the paths they change, not on a shared module label

The sibling notice reported two open tasks as siblings when they waited on a common entry and shared a module label,
and writers chained them on that.
A label covers many packages, so tasks changing different files waited on each other.
Overlap is now judged by paths: two tasks overlap when a path of one is equal to or under a path of the other.

- A task or note takes an optional `touches` field: the repository-relative directories or files its change should touch.
  Paths are stored cleaned; malformed ones are refused, and a project carries none.
- A task with a run status is judged by the paths its branch changed against its parent
  and the targets its plan's cards name, instead of its `touches`.
- Where either side has no paths, a shared module label still counts.
  The sibling notice then names the tasks without paths and asks for `touches` rather than a chain.
- The same rule drives the release offers, the draft-offer line and the triage waits on notes.
- New `lym board deps audit` lists `depends_on` links between open tasks whose paths share nothing.
  It writes nothing.
- The `ly:board` skill, the draft-offer stencil and the beam triage spec tell writers to fill `touches`
  and to chain on shared paths.
  The triage agent may write `touches` when it makes or releases a task.

## Design decisions

- A run's paths are read only from a worktree on this machine.
  When nothing reads, the task's recorded `touches` stand in.
- The audit leaves out a link where either task has no paths.
  A listed link is only a candidate for removal, since a task can depend on another's result without sharing a file.
- A change to `touches` is no scope change, so an entry held by a run accepts it.

## To check by hand

- The draft-offer line (`offerLine` in `internal/autonomyengine/release.go`) says `overlaps` for every match,
  including one that rests on a module label alone.
  Check that its wording does not mislead.
- `contracts/stencils/autonomy/autonomy-kind-draft-offer.md`: check how it treats a named task that has a run status.
  It says to add the task without comparing `touches`.
- `contracts/specs/beam-triage-spec.md`: the triage agent may not write `touches` on a task outside its listing.
  Check that keeping the wait and reporting that task is the right instruction.
- The same spec states the overlap rule on `touches` alone, so waits the triage agent works out from it
  ignore a started run's changed paths and plan targets.
- `internal/hubboard/runpaths.go`, which reads a run's branch and plan paths, has no test here; the board tests stub it.
  Run `lym board deps audit` and a `set-deps` against a hub with a started run to see real paths come through.

## Merge danger

**Door:** one-way
**Blast radius:** board
