# Let a hub's runs write its sandbox hubs' config and board

A run session, meaning a session whose strand name carries a task slug, could not write hub-wide config or create tasks on any hub.
That blocked the runs of a hub that owns sandbox hubs on the same machine from setting those hubs up themselves.
Now a hub names its sandbox hubs, by shortname, in a new key, `creel.sandbox_hubs`.
Its run sessions may make those two writes on a listed hub.
They stay refused on their own hub and on every hub the list leaves out.

## What changes

- **`creel.sandbox_hubs`** (`internal/creelconfig`): a list of shortnames that defaults to empty, so a hub owns no sandbox until it sets the key.
  The key is classified guard, like `creel.trusted_hubs`, so a worktree's local override cannot set it.
- **`internal/sandboxhub`** (new): one place decides the permit for both guards.
  `Permits` is the pure rule.
  The session must carry a task slug, the written hub must have a shortname other than the session's own,
  and the session hub's list must name it.
  `RunMayWrite` reads the written hub's shortname from its Bolt record.
  It then finds the session's hub through the machine record of hubs and reads that hub's `creel.yaml`.
- **Hub-wide config writes** (`internal/configcli`): the guard on the default and machine layers asks `sandboxhub` before it refuses a slug-carrying session.
  The prime-worktree check still applies, so the write must run from the sandbox hub's prime.
  The refusal's way forward now also names listing the hub in `creel.sandbox_hubs`.
- **Task creation on a board** (`internal/boardengine`, `internal/boardcli`): `Config.SandboxOwnerRun` lifts the refusal of a write that creates or promotes a task.
  The board reads it only when that refusal would otherwise fire, so other writes never touch the machine record.
  `lym board` sets it from the working directory's hub. A board reached by `--board-path` gets none.

## Design decisions

- **The key lives in creel's config.** `creelconfig` already holds the hub-to-hub trust key and is a small package both guards can import.
  Putting the key in the fabric module would have pulled the fabric engine into the board engine.
- **Sandboxes are named by shortname, not by repository.** Sandbox hubs sit beside their owner on one machine, where a shortname resolves to exactly one hub.
  Two hubs that share a repository could not be told apart by repository name.
- **A permit check that cannot read refuses the write and names the cause.** It never fails open.
  Examples are a state directory that does not read, a session hub missing from the machine record, or a `creel.yaml` that does not load.
- **`_tenter/` policy needs no lym change.** No lym program writes `_tenter/`, and only the operator approves a policy, from a host shell.
  The only thing that keeps a run from editing another hub's `_tenter/` is its tent's grants, and this change leaves those alone.
  A tented run reaches a sandbox hub's files only once its tent policy grants that hub.
  The same holds for the machine record that the permit check reads.
- **Left as they were:** the warning that board writes give about a task body naming such steps.
  Also unchanged: the run-session refusal of replacing an entry's stored record, the worktree-layer `beam.autonomy_cells` guard,
  and the fabric guard that confines a task session's fabric verbs to its own hub.
  The request covered hub-wide config and task creation only.

## Tests

- `internal/sandboxhub`: a table test of `Permits`, with rows for each refusal reason, the permitted cases and an unreadable list.
  There is also a flow test of `RunMayWrite` over hubs on disk.
  The flow test sets the state directory through the environment, so it does not run in parallel.
- `internal/boardengine`'s `TestTaskCreationGuard` gains rows:
  a sandbox owner's run creates and promotes a task, a non-owner run is refused, and an unreadable list refuses.
- `internal/configcli`'s `TestDispatchLayers` gains a row where the sandbox owner's run writes and commits the default layer from the prime.
  Its existing slug-session refusal row now also checks that the way forward names `creel.sandbox_hubs`.
- `internal/creelconfig`'s `TestLoadConfig` reads the new key.

I ran none of these tests in this change.
The packages were built and vetted, and the changed comments were linted.

## Merge danger

**Door:** two-way
**Blast radius:** guards
