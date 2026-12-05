# Closed area: window, hibernate and deploy become supervisor verbs

Inside a closed area, opening a host terminal window, hibernating the machine and deploying a landed commit could not work, since each needs the host.
Each now goes through a fixed verb of the area's supervisor that takes no command line from the area.
`lym ide` refuses inside an area.

## What changes

- **Supervisor verbs** (`internal/areaengine/hostexits.go`): three verbs, each with a client for processes inside the area.
  - `window` takes only the name of a worktree directly under the hub root.
    It refuses a name that is more than one path element, and opens the worktree with `openat2`, `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH` from a descriptor on the hub root.
    It builds the window title from the name, keeping only ASCII letters, digits, dot, underscore and hyphen.
  - `hibernate` calls the supervisor's hibernate function, `systemctl hibernate`, and nothing else.
  - `deploy` records a full commit id as the pending deploy in a deploy record in the area state directory.
- **Host side of the window** (`internal/areacli/hostexits.go`, `placewindow.go`):
  - The supervisor starts a separate Konsole that runs the host's `lym reed attach --hub <root> --hub-key <key> --worktree <name>`, with no shell around it.
    `termwindow.KonsoleSeparateArguments` builds Konsole's arguments.
  - It then starts the hidden `lym area place-window` with Konsole's pid, its cwd in the area state directory.
    That verb reads nothing under the hub root, keeps its remembered places and logs in the state directory, registers its own run-process record there, and runs no window command.
- **`lym reed attach` with flags** (`internal/reedcli`): with `--hub`, `--hub-key` and `--worktree` the attach takes its hub from the flags, never from its cwd.
  It refuses a key that is not the hub root's.
  Before it reads anything, it enters the worktree through `areaengine.ChdirWorktree`, which also refuses a directory whose parent is not the hub root, and then attaches under the area.
  The reed pre-run that loads config from the cwd is skipped for this form.
- **`lym reed window` inside an area** asks the `window` verb with the worktree's name.
  It ignores `--title`, loads no desktop config and runs no window command.
- **`lym area deploy`** (`internal/areacli/deploy.go`, `deploygit.go`), run by the operator from a host shell:
  - It requires `repository`, `deploy` and `deploy_branch` in the area file and validates them before any git call.
  - It fetches the branch from `https://github.com/<repository>.git` into its own clone in the area state directory, with the URL and refspec given on every fetch.
    It takes nothing from the hub's git config, hub config or records.
  - It refuses a pending commit not on the fetched branch, naming two ways forward: wait for the landing's push and run it again, or `--drop`.
  - With no last deployed commit recorded it refuses, naming `--since <commit>`, which records that commit.
  - It shows the commits and diff stat from its clone, asks for confirmation on stdin, and only then runs the deploy command in the clone.
    The command gets the host environment minus every variable whose value lies under the hub root, so the area's Go caches are never used.
- **Land row** (`internal/battenshed/land.go`, `internal/battencli/land.go`): inside an area a due deploy is no longer skipped.
  The row records the prime's landed HEAD as the pending deploy through the supervisor and asks for the tip's push.
  It then lands, with a notice naming `lym area deploy`.
- **Hibernate** (`internal/hibernatecli`): inside an area the request still pauses every session, and then asks the `hibernate` verb instead of running `systemctl`.
- **`lym ide`** refuses every subcommand inside an area, because VS Code on the host runs git over repositories the area writes.

## Design decisions

- The routing of `lym reed window` inside an area lives in `internal/reedcli/window.go`, where the verb is defined.
  `termwindow` only provides the Konsole arguments the supervisor uses.
- `place-window` places with the desktop template's built-in `window_placement`, which is `off`.
  So it records the window but does not move it until that default changes.
  No window-watch process exists in the placement flow, so the only run-process record is the placement child's own.
- Inside an area, `lym reed window` also refuses a worktree whose hub key is not the area's.
- A commit on `deploy_branch` is any commit the area's token could push, so the on-branch check proves only that the commit reached the branch.
  The operator's confirmation after seeing the commits and diff stat is what gates the deploy; nothing deploys without the operator's command.
- An area process with a write grant on an area account directory can swap its settings link or remove its plugins link, but reaches no link target.
  Those directories belong to the area, so the swap stays inside it, and no guard is built against it.
- Issue #356 (the Landlock allow list for per-account Claude config directories) stays open:
  this change only settles the link-swap question above and builds no allow list, so it carries no `Closes` line.

## Tests

- `areaengine.TestHostExitInputs`: worktree names, titles and commit ids.
- `areacli.TestArea` covers two areas:
  - The host exits: the `window` verb refuses `x/wt` without running the nested reed config's tmux script, and the `hibernate` verb reaches a fake `systemctl` that sees no seccomp filter.
  - The deploy flow: a commit not on the branch is refused, `--drop` clears it, a first deploy refuses without `--since`, and a confirmed deploy runs from the clone.
    The area file's repository is mapped by `insteadOf` to a local bare repository, and the prime's origin points at another.
- `reedcli.TestAttachHostForm_RefusesBeforeReadingAnythingUnderTheHub`: a wrong hub key, a symlinked worktree, an unclean hub path and a partial flag set all refuse, and the linked tmux script never runs.
- `battenshed` Land rows: inside an area the pending deploy is recorded, `RunDeploy` never runs and the notice names `lym area deploy`; a failed record is Stuck.

## To check by hand

- Landlock ABI 9 has never run on either machine, and tests that need it skip on a lower kernel, naming the missing ABI.
- The checks that need a live Konsole and KDE session are not automated:
  the title stripping of `;` and `=` in the window's Konsole and placement-child arguments,
  the refusal of a worktree that is no direct child of the hub root,
  and placement that never runs a script the hub's desktop config names and writes nothing under the hub root.
  The name and title rules are pinned by `TestHostExitInputs`, and the refusal of `x/wt` is checked from a pane in `TestArea`.

## Merge danger

**Door:** two-way
**Blast radius:** area
