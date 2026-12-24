# Measure on a real laptop that a farm server under its unit uses no swap

`peer-carried-far-followup-6c2500` · Note · enhancement, farm

The operator serves one run on a laptop through the systemd user unit while `/proc/swaps` lists its swap file.
Record `/proc/swaps`, and the server cgroup's `memory.swap.max`, which should read 0, and its `memory.swap.current` after the run, which should read 0.
The tests use a stand-in swap table and cgroup directory, so none shows this under a real unit.
The ruling leaves it because a run's session may change no serve setting on a real machine.

The arbiter of run peer-carried-farm-runs left this work outside the run when it ruled finding F5 of round 1 at Code-Bouncer: Keep the code and accept the D13 laptop criterion as an unproven gap at landing; the operator measures it at the first laptop deploy.
