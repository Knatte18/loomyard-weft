# Stop a running action, report how each ended, and add replaces_lym

A hanging action script blocks every landing into the prime's branch, and nobody was told how an action ended.
This change adds a stop verb, reports to the orch and the operator, and handles a script that installs a new lym.

## Stopping an action

`lym action stop <slug>` marks the run as stopped, then ends the runner and its script.
The action settles as `failed`, naming the caller.
Only the operator and an orch may run it, and only on the machine the action runs on.
It refuses a run that already has an outcome.

The runner checks the mark before it takes its locks and again right before the script.
It reads the mark once more, under the record's lock, when it records its outcome,
so a stopped run is never recorded as a success, an exit code or "not started".

## `replaces_lym`

A script in `action.scripts` can set `replaces_lym: true`.
The prime's dobby then settles a success as `done` only once it runs the installed binary,
so that what waited on the new version starts from a dobby that has it.
The wait ends after 30 minutes, and there is none where the dobby cannot re-exec;
the report then asks for a dobby restart.

## What the orch and the operator are told

The prime's dobby tells the orch once of each of these, through the run relay:

- A done action: a notice with the script and the commit.
  A done action the dobby first sees more than an hour after it settled is not told.
- A failed action: a new `action-failed` relay item with the failed step, the commit, the entries still waiting,
  and, on the machine that ran it, the log's path and the end of the output.
- A draft whose waits are all met: a notice that it needs a release.

For a script with `operator_release`, a failure and a waiting draft also go to the operator as a knock-off,
which holds no script output.
The hub's event record gets an important event when a run starts and when an action settles.

The reason that holds back a hibernate or a hub pause now names the action whose script holds the land lock.
The board's refusals on a running action name `lym action stop`.

## To check by hand

- Not run on Windows: check that the runner holds its named job there and that `lym action stop` ends it.

## Merge danger

**Door:** two-way
**Blast radius:** actions
