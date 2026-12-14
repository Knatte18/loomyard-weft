# Keep the farm server's git off tenter's freeze verb

`farm-git-off-tenter-freeze` · Task · bug, farm, gate, git

Depends on: [`farm-release-swap`](design-farm-release-swap.md), [`hub-view-actions`](design-hub-view-actions.md), [`dev-lym-static-farm`](design-dev-lym-static-farm.md)

## Seen

hub-view-actions' Finalize gate failed `TestFarmWorktreeFlowsOnOneLiveFarm/MatchesLocalAndSeesTheWorktree` (`internal/gatecli`) three times on neve, 19:26Z to 19:31Z on 2026-12-14, then passed on the unchanged branch at 19:33Z; on septim it passed.
The fixer's suspected cause, not confirmed:
since ea21839df the farm server is lym itself, so `internal/gitexec` (`freeze.go`) runs its git through `lym tenter freeze` whenever a tenter start is registered under `$XDG_RUNTIME_DIR/tenter`.
Inside the farm server's namespaces that seems to fail, and `gaterun.UntrackedFiles` (`internal/gaterun/strayfiles.go`) then logs at Info only and skips the stray-file check.

## Idea

Confirm the cause first.
Then keep a farm server's git off the freeze verb, and make a failed untracked-files listing in a gate run fail or warn visibly rather than skip at Info.
