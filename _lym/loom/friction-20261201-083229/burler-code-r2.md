# Burler fix, code round 2

The red-check rule needs a restore point, and I made one with a temporary commit.
lym pushed it within the session, so it could not be reworded afterwards, and the branch now holds "WIP red-check base" commits with the real change under them.
A fixer instruction naming a restore method that never gets pushed would avoid this.

The `gatecli` test binary's memory limit counts every farm server and Go build its tests start.
Moving rows onto a real server hit the limit twice before the rows fit.
