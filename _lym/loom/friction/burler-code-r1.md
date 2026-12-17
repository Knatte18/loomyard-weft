# Fixing code round 1: host step, one confinement

The first `--guards` run failed on a test-only-code guard that the range had broken before this round, since its first commit removed the last production callers of two exported functions.
The review did not raise it, and clearing it meant removing both and moving their tests before any finding could be committed.

Ending the step-long freeze hold before a lock wait had to be done at each wait separately.
The review named one, the self-check found two more, and nothing enumerates the blocking waits a host step can reach.
