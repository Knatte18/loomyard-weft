# Stage 2 of the closed area: window, hibernate and deploy as supervisor verbs, and lym ide refused inside

`area-host-exits` · Task · feature, termwindow, hibernate, batten, ide, deploy, reed · draft

Decision record: [Sketch](decision-area-host-exits.md)

Depends on: [`area-seccomp-core`](design-area-seccomp-core.md)

Builds Stage 2 of P7's decision record: D13.
It starts only after the operator's stop of D14 step 3, at which the operator decides whether the Stage 1 area works well enough to go on.
Until it lands, the operator opens windows, hibernates and deploys by hand from a host shell (D14 step 4).

## Builds

- D13 `window`: takes the name of a worktree that is a direct child of the hub root, opened with `openat2`,
  `RESOLVE_NO_SYMLINKS` and `RESOLVE_BENEATH`, and builds the title from the name.
  It runs Konsole with `--separate` and the host's `lym reed attach`, given the hub root, the hub key and the worktree's name, and no shell after it;
  that attach takes the hub from its arguments and `fchdir`s into the worktree.
  The placement child `lym area place-window` places the window with lym's built-in desktop defaults, its cwd the area state directory.
  `lym reed window` routes to the verb inside an area.
- D13 `hibernate`: `lym hibernate request` pauses every session as today, then asks the verb, which runs `systemctl hibernate` alone.
- D13 `deploy`: Batten's Land row records a pending deploy through the verb, with a notice naming `lym area deploy`.
  `lym area deploy` clones `https://github.com/<repository>.git` into the area state directory and fetches the area file's `deploy_branch`;
  it refuses a commit not on that branch, naming the wait for the landing's push and `lym area deploy --drop`;
  with no last deployed commit recorded it refuses, naming `lym area deploy --since <commit>`.
  It shows the commits and diff stat from its clone, asks for confirmation,
  and only then runs the area file's `deploy` command with the host's toolchain and Go caches.
  It takes neither the URL nor the branch from any hub record.
- D13: `lym ide` refuses inside an area, naming the reason.

## Takes

The core part's supervisor verb protocol and attach client, and the area file loader with its `repository`, `deploy` and `deploy_branch` keys (D2).

## Packages

- internal/areaengine
- internal/areacli
- internal/termwindow
- internal/reedcli
- internal/hibernatecli
- internal/battenshed
- internal/battencli
- internal/idecli
