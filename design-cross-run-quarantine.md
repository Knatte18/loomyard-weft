# Hold a task after three failed runs

`cross-run-quarantine` · Note · enhancement, dobby, board

## Seen (2026-12-01)

The orchestrator survey of October 2026 (Bernstein) holds a task that failed three times across runs, unless the failures were the host's.
In lym, a task whose run fails can be started again by a fresh run with nothing counting the earlier failures.

## Idea

The board counts a task's failed runs, leaving out stops lym classes as the host's or infrastructure's.
At three, dobby starts no further run of it and the task is held for its parent with the failures named.
