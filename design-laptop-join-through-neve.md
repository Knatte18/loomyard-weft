# Join a laptop outside the tailnet to the farm through Neve

`laptop-join-through-neve` · Note · user, farm

A machine that is not on the tailnet is to reach the farm on Septim through Neve.
The way is deployed and has never been tried on real machines.
Each step asks for a yes at a terminal, so run them from a shell outside any lym session.

1. On Neve: `lym peer join --relay`.
2. On the laptop, update lym to the build Neve runs.
3. On the laptop: `lym peer join --send`.
4. On the laptop, on the same network as Neve: `lym peer join knatte@neve`.
   On another network: `lym peer join --ssh knatte@<Neve's address>`.
5. On the laptop: `lym peer list`, which should show Neve as linked, and Septim reached through it.

Tell the orch what each step answered, and it closes this note or files the faults.
