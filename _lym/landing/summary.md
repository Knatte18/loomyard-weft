# Name the way forward when several hubs read one shortname

When two hubs on a machine read the same shortname, for example a hub and a leftover clone,
writes and lookups across hubs are refused.
The old refusals said to remove the extra clone, but not who does it, how, or that no `lym` verb does.
They now say to keep one hub and delete or move the directory of each other hub,
and that no `lym` verb removes a hub or changes a recorded shortname.
All but the hub view's conflict page also say that the operator takes the step.
No verb is added, and no agent gains a way to delete a hub.

The changed refusals:

- `hubregistry.Records.Lookup` and the `creelfake` hub directory share one text,
  `hubregistry.SharedShortnameRefusal`, which lists the clashing paths and the way forward.
- `lym peer link` uses the same text, and lists hub paths where it listed prime worktree paths.
- `sandboxhub.RunMayWrite` names both hubs.
  It says to write the recorded hub instead,
  or, to keep the other one, to delete or move the recorded hub's directory
  and run `lym creel inbox` once in a worktree of the kept hub.
- The Slack channel keeper now names this hub's path as well as the holder's.
- The hub view's conflict page says to delete or move the other hubs' directories from a shell.
  It does not name the operator, although every such refusal is meant to.

## Design decisions

- `hubregistry.ErrSharedShortname` is new and marks only the several-hubs refusal, which still matches `ErrUnresolved`.
- `sandboxhub.Judge` passes a shared-shortname refusal through without appending its own way forward.
  A shortname that no hub records keeps the judge's "name a hub this machine records under that shortname".
- When reading the caller's sandbox list fails with `ErrUnresolved`,
  `Judge` no longer appends "fix that hub's config file", since the refusal already names its own way forward.

## To check by hand

- `RunMayWrite`'s way forward in `internal/sandboxhub/sandboxhub.go`:
  check that "runs lym creel inbox once in a worktree of" the kept hub is a step the operator can follow,
  since the hub container is no git worktree and no `lym` verb resolves there.
- No test reaches the hub view's conflict page, the peer link's shared-shortname refusal
  or the changed error branches of `sandboxhub.Judge`.

## Merge danger

**Door:** two-way
**Blast radius:** refusals
