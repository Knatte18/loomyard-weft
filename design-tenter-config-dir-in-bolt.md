# Point TENTER_CONFIG_DIR at a shared _tenter directory in Bolt

`tenter-config-dir-in-bolt` · Note · enhancement, shuttle, config

## What was seen

lym builds tenter's area ruleset at each start from the hub's geometry plus `area-<hub key>.grants.yaml` in the user's lym config dir (`internal/areaengine/doc.go`).
The grants file is machine-local, so a hub's confinement does not follow it to another machine.
lym calls tenter's library `Restrict` (`internal/areaengine/launcher_linux.go`), not `tenter run`,
so tenter's mount, network namespace and config approval never apply on lym's path.

## The layout (operator, 2026-12-09)

tenter's side, owned by the tenter hub:

- tenter reads its config from the directory `TENTER_CONFIG_DIR` names.
- Without the variable, tenter takes `_tenter/` at the git root of the directory it is started from,
  or in that directory itself outside a repository.
  A plain repository thus carries its own `_tenter/`, committed with its code.
- tenter mounts the config directory read-only inside the confinement.
  Inside a repository that means git cannot change `_tenter/` from within tenter, as a checkout to a branch with another `_tenter/` would;
  config is edited outside tenter, and tenter's approval of a changed policy catches config that arrives by a pull.
- One directory applies; tenter never merges several.

lym's side, this note:

- lym sets `TENTER_CONFIG_DIR` at every tenter start it makes, to one `_tenter/` directory in the hub's Bolt checkout.
  It lies outside every worktree, so no git work in a task worktree touches it;
  every session of the hub shares it, and it follows the hub to other machines through Bolt's git.
- Because lym always sets the variable, a session started at an anchor below the worktree root gets the same config,
  and a `_tenter/` in the code repository is ignored under lym.
- A worktree that needs its own config gets a directory of its own, and lym points `TENTER_CONFIG_DIR` there instead.
- What is machine-specific, such as worktree, Bolt and git common dir paths, lym passes at each start, never through the directory.
  What is the same for the hub moves from the local grants file into `_tenter/`.
  A value passed at a start only fills a placeholder `_tenter/` declares, and tenter validates it;
  it never adds a grant of its own.
- lym's config module stays lym's own; tenter never loads it.

## How lym runs tenter (operator, 2026-12-09)

- tenter keeps its binary, `cmd/tenter`, for standalone use as a wrapper around any binary,
  and tenter uses it itself to test tenter in full.
- tenter also offers a Go module that lym builds into its own binary, as lym does with quarry (`lym quarry`).
  Every tenter verb is reachable through lym as `lym tenter <verb>`, running tenter's own CLI code:
  `lym tenter <verb>` behaves exactly as `tenter <verb>`, so tenter's tests of `tenter run` cover lym's path too.
  lym adds no behaviour of its own; it only fills what a standalone user could pass,
  `TENTER_CONFIG_DIR` and the values of the placeholders `_tenter/` declares.
  `lym tenter run` with no binary named runs lym itself, a default binary and no other behaviour.
- Built (367c52a6c, `lym-tenter-verb`): `cmd/lym/tentermount.go` mounts tenter v0.2.0's `cli.Command` as `lym tenter`.
  lym's root persistent flags still reach the subtree, and lym's package initialisers still run in its processes;
  `lym tenter run` with no binary, the `TENTER_CONFIG_DIR` and placeholder fill, and everything below are not built.
- When tenter is on for lym in a repository, `lym` wraps itself once, at the outermost start:
  - Every `lym <command>` checks first whether it already runs confined.
    If not, it execs itself as `lym tenter run lym <command> <args>`; the inner lym sees it is confined and runs the command.
  - `lym tenter run` is never wrapped, as it is the wrapper itself.
  - The check reads the kernel's state, such as the seccomp and `NoNewPrivs` fields of `/proc/self/status`,
    beside any marker tenter passes, so a confined agent cannot escape by clearing a variable.
  - Every command thus gets confinement from this one check, with no wrapped variant per command and no loop.
- Some starts stay outside the confinement:
  lym's supervisor starts outside and wraps the rest,
  and the approval, `tenter approve` and `lym tenter approve` alike, refuses to run confined,
  so an agent can never approve its own config.

## Who changes `_tenter/` (operator, 2026-12-09)

- lym and every agent it runs, the orch included, may read `_tenter/` and never write it.
  An agent may help the operator work out what the config should hold, as a draft in `.scratch/` or in chat.
- The operator makes every edit by hand, from their own terminal outside tenter, and commits it to Bolt.
  lym gets no verb that writes `_tenter/`, and no lym program, dobby included, writes it.
- The order is: edit, commit, approve, restart lym, so every new tenter start reads the approved config.
- A changed config is never approved unattended:
  tenter refuses to start on a config whose hash the operator has not approved from outside tenter,
  and lym reports that refusal as a stop that waits for the operator.
  This approval is the lock that matters, since an agent that can write Bolt's git could commit a change to `_tenter/` without touching its files.
- The approval shows the diff against the last approved content and the commits that changed `_tenter/` since,
  and stores the approved content, not only its hash.
- The approval store is per machine and lies outside every write grant of every confinement.
- A Bolt pull that brings in a change to `_tenter/` is detected, and lym stops cleanly with the approval as the way forward.

## Bolt's git inside the confinement (operator, 2026-12-09)

An agent that can write Bolt's `.git/hooks` or `.git/config` can plant code that runs unconfined
when the operator commits `_tenter/` from a host shell.

- Bolt's `.git/hooks` and `.git/config` are read-only inside every confinement lym starts.
- The approval reads the files in `_tenter/` directly, never through git.

## A kernel that cannot enforce the config (operator, 2026-12-09)

The user of the tool is responsible for working safely; lym offers what is needed and never decides for them.

- tenter reports what it can enforce on the running kernel, such as a missing Landlock, too low an ABI or no mount namespace.
  On stock Ubuntu, AppArmor blocks unprivileged user namespaces, so the network namespace can be missing.
- The approval binds the config's hash together with tenter's enforcement report.
  A start whose report matches the approved one goes on unconfined where enforcement is missing,
  and lym warns once per start, on its status bar and by mail to the orch, naming what is not enforced.
  A layer that was enforced at approval and is missing now needs a new approval before the start goes on.
- The seccomp filter never drops: a start that cannot install it refuses.
- `required: true` in `_tenter/` makes tenter refuse to start on any missing layer instead,
  and lym reports the refusal as a stop that waits for the operator.
  The flag exists for those who want it; the operator does not expect to turn it on.
