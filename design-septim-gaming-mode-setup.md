# On Septim: take the new farm script, the thread count and gaming mode into use

`septim-gaming-mode-setup` · Note · user, farm

`main` holds a new Windows script for the farm machine: the farm starts only by hand, its window sets how many threads it may use,
and gaming mode lowers that by itself while a listed game runs.
The same script also announces the machine on the local network and listens there for others,
so it adds the firewall rule `lym local network` for UDP port 42100 from the local subnet.
None of it is in use before these steps, and none of the Windows part has run on a Windows machine.

1. Install the `lym` of `main` on Neve and Septim, when it suits. This is a deploy, which the operator decides.
2. On Septim, in Ubuntu, run `lym peer start`. It writes the new Windows script and names it.
3. On Septim, run that script as administrator. It replaces the shortcut `Farm on-off` with lym's own.
   Never run the `lym-farm-setup.cmd` that lies there from before: it brings back the tasks that start the farm unasked.
4. Remove the rule on `vmmemwsl` in Process Lasso, since it overrides what the farm window sets.
5. Turn the farm off and on with the shortcut, and leave the farm window open: the limits hold only while it is.
6. In the farm window, press `t` for three quarters, which is 24 of the 32 threads. The farm remembers it.
   `a` is every thread, `h` half (one CCD), `q` a quarter, and a typed number followed by Enter any other count.
   The window should show CPUs 8-31 for the farm and 0-7 left to everything else, with no lasting `THIS DIFFERS` line.
7. When a game needs more room than that by itself, list it, on Septim in Ubuntu outside any lym session.
   Name the games, or a whole folder: `lym peer gaming --program game.exe --program 'D:\Games' --cpus 16-31 --slots 2`.
   Start a listed game: the window should name it and show CPUs 16-31. Stop it, and the 24 threads should be back.

## What the orch checks from Neve while the admin link is open

- The CPU sets of `vmmemWSL` and `AllowedCPUs` on the farm user's slice agree with the window, also with a run going, and match the CCDs and sibling threads.
- A count picked while a listed game runs moves the CPUs and leaves gaming mode's slot limit in force.
- The count is in force again after a restart of WSL and of the farm.
- Closing the farm window lifts the CPU sets and the Linux hold, also when a game held the farm, and ends the `gaming-follow` process.
- `lym peer list` in Ubuntu on Septim shows the other lym machines on the same network.
- With the farm off and no gate running, `wsl --terminate Ubuntu` leaves it stopped: some minutes later `wsl --list --running` still does not list it.

When a laptop is on the same network, the operator runs `lym peer join henri@septim` there with no tailnet or relay, while the farm window is open.
It should link by name.

## Games that need no entry on the list

- Resonance: A Plague Tale (operator, 2026-12-26): bound by the GPU and uses little CPU.
  With the farm at every thread it was a little in the way; 24 threads is the count to try with it.
