verdict: fixed

## Parent changes

## Fixes

No commit: the failing test passes on the unchanged task branch, so the failure needed no change on it.
`TestFarmWorktreeFlowsOnOneLiveFarm/MatchesLocalAndSeesTheWorktree` (internal/gatecli) failed during the gate's local rerun on neve, at 19:27Z.
It failed the same way in two reproductions there, at 19:29Z and 19:30Z: the tier7 farm run exited 0 with no stray-file line for `wt/left.txt`.
It passed on the unchanged tree at 19:33Z (`lym gate test --tier 2 --host local ./internal/gatecli -- -run '^TestFarmWorktreeFlowsOnOneLiveFarm$'`, 5 passed).
In the same landing gate it had passed on the farm machine septim.
The task's changes in gatecli and gaterun are refactors and renames only, so they do not reach the stray-file check.
Suspected cause, unconfirmed: since main's ea21839df the farm server is lym itself.
Its gitexec calls therefore run git through `lym tenter freeze` whenever a tenter start is registered under `$XDG_RUNTIME_DIR/tenter`,
and inside the farm server's namespaces that seems to fail.
`gaterun.UntrackedFiles` then skips the check, logging only at Info.
The last local pass of this test before these failures was at 17:02, and `/run/user/1000/tenter` changed at 19:31Z.
A gate rerun should pass while no tenter start is registered on this machine.
The parent has a note suggesting a follow-up on main.
