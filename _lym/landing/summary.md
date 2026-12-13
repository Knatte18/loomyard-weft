# Refuse sandbox-permitted writes to a hub's creel config

A run session that may write another hub only because its own hub lists that hub in `creel.sandbox_hubs`
is now refused a write of that hub's `creel` config.

Before, such a run could add its own hub to either of two lists in the sandbox's `creel` config.
In `creel.sandbox_hubs`, that let the sandbox's runs write the hub-wide config of, and create tasks on,
the run's own hub, which refuses the run itself those writes.
In `creel.trusted_hubs`, it made the sandbox obey the orch of the run's own hub.
The other hub-wide config modules and task creation on the sandbox's board are still permitted.
The operator or the hub orch writes the sandbox's `creel` config from its prime worktree.

## Design decisions

- The refusal covers the whole `creel` module, not only the two hub lists.
- `configcli`'s hub-wide write guard now takes the written module's name.
- `lym config preset` asks the guard about every module it writes before writing any,
  so a refusal of a later module leaves no earlier one written.
- `lym config reconcile --layer default` passes an empty module name, so this refusal never applies to it.
  A reconcile sets no value of its caller's choosing.
- As before, the guard stops a mistaken write, not a determined agent: it reads the session's strand name and nothing else.

The exception is also stated in package docs, `docs/overview.md`, the `creel.yaml` template comment,
the board's warning about steps a run is refused, the board skill, and the discussion, plan and review stencils.
The `internal/sandboxhub/` row of the source tree in `docs/overview.md` still describes the permit without it.

## To check by hand

- Check the wording of the `creel` exception to the sandbox permit in the agent stencils:
  `loom-template-discussion.md`, `loom-template-plan.md`, `loom-rubric-discussion-review.md`
  and `loom-rubric-plan-review.md` under `contracts/stencils/loom/`,
  and `contracts/stencils/burler/burler-review-format.md`.

## Known gap

In `hubWriteRefusal` (`internal/configcli/hubwide.go`), the refusal for a task session without the sandbox permit
suggests listing the hub in `creel.sandbox_hubs` even when the module being written is `creel`.
Listing it there would not permit that write.

## Merge danger

**Door:** two-way
**Blast radius:** configcli
