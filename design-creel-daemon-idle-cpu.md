# List creel's strands without a tmux status per worktree

`creel-daemon-idle-cpu` · Task · enhancement, creel · running · Code-Burler-Review

The busy hub's `creel daemon` used about 10 % of a CPU in both measured windows, two thirds of it in processes it started; two quieter hubs' daemons used about 7 CPU-s per 570 s each.
By reading the code, listing the strands asks each worktree with strands for its tmux status, every 1 to 8 s while mail pends and every 30 to 50 s from the sweep.

Fix idea: list the strands with one tmux listing of the hub's server.

Evidence: `docs/research/hub-services-cpu-profile.md`.
