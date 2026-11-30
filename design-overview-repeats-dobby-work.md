# Draw the overview without judging the runs a second time

`overview-repeats-dobby-work` · Task · enhancement, batten

Depends on: [`plan-ahead-start`](design-plan-ahead-start.md), [`dobby-tick-judges-all-runs`](design-dobby-tick-judges-all-runs.md)

`batten overview` used 10 to 12 % of a CPU under both measured loads.
Each poll (1 to 8 s) lists and judges every run as the dobby does, then judges each run again for what it owes.
That listing also settles code tips and starts pushers, so a display pane acts on runs, and `lym beam status` says it starts nothing while building the same view.

Fix idea: draw from what the dobby already read and recorded, and read without acting.

Evidence: `docs/research/hub-services-cpu-profile.md`.
