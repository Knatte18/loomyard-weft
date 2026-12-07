# Measure hub load before and after the pushed reed status bars

`reed-status-bar-followup-458f2e` · Note · enhancement, reed

The board entry of reed-status-bar-cost asks for the load before and after the change, with the same number of runs in flight. That run could record only per-call costs of the removed bar verbs, because the after figure needs its binary installed on the hub and running there. Once it is installed, count lym processes and the CPU they use with a fixed number of runs in flight, once on the old binary and once on the new one, and record both figures.

The arbiter of run reed-status-bar-cost left this work outside the run when it ruled finding F6 of round 1 at Code-Bouncer: Accept the missing after figure for landing. The load with the same number of runs in flight is measured before and after once this binary is installed on the hub. No run agent can take that measurement before the merge.
