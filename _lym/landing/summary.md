# Let a hub's runs write its sandbox hubs' config and create tasks

A run session was refused writing another hub's hub-wide config and creating tasks on its board,
so only the hub orch or the operator could change a sandbox hub that a hub owns.
A hub now lists the sandbox hubs it owns, by shortname, in the new `creel.sandbox_hubs` key,
and its run sessions may make those two kinds of write on them.
Every other hub still refuses them, and a run's own hub does too.

The key is empty by default, so no write is newly permitted until a hub lists one.
This change sets it on no hub:
it is hub-wide config of the owning hub, which that hub's own runs cannot write.

The config refusal, the board's steps warning, the loom and burler stencils, the board skill
and the docs state the exception.
The board's refusal to create or promote a task does not name it, except when the ownership check itself fails.
Cloning a hub stays refused to a run.

## Design

- The new `internal/sandboxhub` package holds the one decision both `lym config` and `lym board` consult.
- The list is read from the `creel.yaml` of the session's own hub, found by shortname in the machine record of hubs.
  The key is classified guard.
- The written hub must be at the path that record holds for its shortname,
  so a second clone of a sandbox hub is refused.
- A record or config that does not read refuses the write and names the cause.
- A hub-wide config write still has to come from the written hub's prime worktree.
- The permit guards against a mistaken write, not a determined agent: it trusts the session's strand name.
- `_tenter/` policy and tent grants stay operator-side:
  the policy is operator-edited and operator-approved, and no lym program writes it.

## To check by hand

- No test drives the permitting path through the two production wirings,
  `sessionOf` in `internal/boardcli` and `realHubWriteGuard` in `internal/configcli`.
  After listing a sandbox hub, try one config write and one task creation on it from a run session.
- `sandboxhub.RunMayWrite` compares the recorded hub path with the caller's resolved path after `filepath.Clean` only.
  Check that a hub recorded through a symlinked path is not refused.
- The steps warning stated the old refusal without the sandbox exception,
  in `outsideRunStepsWarning` (`internal/boardengine/outsidesteps.go`) and the docs beside it.
  Check that the new wording limits the exception to config writes and task creation.
- The stencils stated the hub-wide config refusal without the sandbox exception,
  in the loom templates and rubrics and the burler review format under `contracts/stencils/`.
  Check the narrowed rules.
- This change grants no write of a sandbox hub's `_tenter/` policy.
  A tented run also reaches a sandbox hub's files, and the machine record of hubs the permit reads,
  only through tent grants the operator approves, and the text this change adds does not say so
  (`internal/creelconfig/doc.go`).
- A run of the owning hub can write a sandbox hub's `creel.sandbox_hubs` to list the owner.
  That sandbox's runs can then write the owner's hub-wide config and create its tasks,
  which routes around the refusal on the owner's own hub (`internal/sandboxhub/sandboxhub.go`).
  This is accepted, as a limit of a guard against mistaken writes.
- The `internal/creelconfig/` row of `docs/overview.md` calls the trusted hubs "shortnames",
  while `creel.trusted_hubs` lists repository names.
  The wording predates this change and is left as it was.

## Merge danger

**Door:** two-way
**Blast radius:** config
