# Refuse a session launch whose tent can write files lym runs untented

Some code lym runs outside every tent stays safe only while the tent's policy keeps its files read-only:
paths 9, 12, 13 and 14 of `docs/research/llm-code-run-unconfined.md`.
lym never writes `_tenter/`, so it now checks the policy instead.
While `shuttle.tenting` is on, the check start before each session launch probes, from inside the session's own tent, whether the session could write any of:

- the account's Claude plugin tree, its `settings.json` and its `.credentials.json`;
- Bolt's `_lym/config/` and `.lym/config/`;
- lym's install directory, the directory of the running `lym` binary, which the daemons execute again;
- the prebuilt `lym` binaries under Bolt's `.lym/gate/prebuilt`;
- the `config`, `config.worktree` and `hooks/` of the worktree's repository and of Bolt.
  The records store shares Bolt's git common directory, so Bolt's entries cover it.

A path the session could write refuses the launch, as a tenter refusal does.
The error names each such path, the grants file to change and the `tenter approve` line.

## How it works

- `tenting.Confinement.Check` takes the paths to probe.
  The check's shell line inside tenter changes from `:` to a probe script, and `Check.Writable` reports what it found.
  A directory counts as writable when a new file can be made in it, and a regular file when it opens for appending.
  A missing path counts as writable when a file can be made in its nearest existing directory.
  The probe removes the file it made at once, and its append writes nothing, so no guarded file changes.
- `shuttleengine` builds the path list in `guardedPaths`, from Bolt and the worktree root, using `dotgit.Geometry.ProgramPaths`.
  The engine adds its own account paths through the new `Launch.GuardedPaths`.
  Claude's `Prepare` and `OpenLaunch` name the launched account's plugin tree, settings and credentials.
  Codex's `Prepare` names the Claude plugin tree whose session-start hooks it runs, carried on the new `UserSetup.PluginTree`.
- A restart of a running session into tenter probes lym's own paths before it stops anything.
  The engine's account paths are probed at the restart's launch.

## Design decisions

- The probe makes a write, not an `access(2)` call.
  Landlock does not show in `access(2)`, so on a machine without tenter's namespaces layer `test -w` would call every owned path writable.
- The made file carries a random nonce in its name.
  Concurrent checks each run in their own PID namespace and see the same shell pid, so the pid alone would let them collide.
- A directory is probed at its own path.
  A policy that grants write on a subdirectory beneath a guarded directory alone, such as one plugin's install directory, goes unseen.
- The records store's own `config.worktree` is not probed:
  the session runner is told no records checkout, and git reads that file only once the shared config, which is probed, turns it on.
- A Codex session is not checked against Codex's own account files, which the requirement does not name.
- `sharedAccountEntries` now names its entries through constants, `accountSettingsFileName` among them.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle

A policy that grants write on any guarded path now stops every session launch under tenter until the operator narrows it and approves it again.
Another change in flight reworks `checkTenterStart` and its check seam in `internal/shuttleengine/tenter.go`,
so the two meet in that function and in `tenting.Confinement.Check`'s callers.
