# On Septim: take the new farm script and gaming mode into use

`septim-gaming-mode-setup` · Note · user, farm

`main` holds a new Windows script for the farm machine: the farm starts only by hand, and gaming mode keeps the farm away from the CPUs a game uses.
The same script also announces the machine on the local network and listens there for others,
so it adds the firewall rule `lym local network` for UDP port 42100 from the local subnet.
None of it is in use before these steps.

1. Install the `lym` of `main` on Neve and Septim, when it suits. This is a deploy, which the operator decides.
2. On Septim, in Ubuntu, run `lym peer start`. It writes the new Windows script and names it.
3. On Septim, run that script as administrator. It replaces the shortcut `Farm on-off` with lym's own.
   Never run the `lym-farm-setup.cmd` that lies there from before: it brings back the tasks that start the farm unasked.
4. Turn the farm off and on with the shortcut, and leave the farm window open.
5. On Septim, in Ubuntu, outside any lym session, set the list. Name the games that need it, or a whole folder:
   `lym peer gaming --program game.exe --program 'D:\Games' --cpus 16-31 --slots 2`
6. Remove the rule on `vmmemwsl` in Process Lasso, since it overrides gaming mode.
7. Start a listed game. The farm window should name it, and the farm should keep to CPUs 16-31.
   Stop the game, and the farm should have every CPU back.

The orch can check steps 3 to 7 from Neve while the admin link is open.
