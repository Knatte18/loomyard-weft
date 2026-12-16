# Stop the bashrc warning in a tent

`tent-bashrc-denied` · Task · bug, shuttle · running · Code-Burler-Review

Every shell command of a tented session prints `/home/knatte/.bashrc: Permission denied`.

Idea: grant a read of the shell rc files in the shipped agent policy, or start the tented shell without them.

Found in the lyt trial, docs/research/area-trial-lyt-steps-4-7.md.