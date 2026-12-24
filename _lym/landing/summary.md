# Start released board actions and run their scripts under the land locks

A released action on the board waited, and nothing started its script.
The prime's dobby now starts it, a detached runner runs the script in the prime, and the dobby settles the action.

## Start

The dobby of the prime starts one action at a time, in release order, on the machine that owns the prime,
once every `depends_on` is met and the action is not parked.
A pause of the hub, an adopt hold, an owed catch-up, a replaced binary or an open front task of the prime holds the start.
Run caps and accounts do not.

- The action gets the status `running`, a run id and the machine's name, and the runner starts as the hidden verb `lym action run`.
- An action whose script `action.scripts` no longer names settles as `failed` at its start.
- A script with `operator_release` starts only on an operator's release that names it; otherwise the action returns to draft.

## Run

The runner (`internal/actionengine`, `internal/actioncli`) takes the land lock and then the parent lock of the prime's branch,
waits for clean tracked files, pulls, waits until origin holds HEAD, and runs the script with `timeout_min` as its limit.
The waits for the two locks have no limit.
The clean wait, the prime lock, the pull and the push wait each have a limit of 10 minutes,
and a failure names the step that ran out.

While the script runs, landings into the prime's branch wait, and so does every `Land` row of the hub,
whatever branch it lands into.
A hub pause and hibernate wait for the script too.

The run succeeds only when the script exits 0 and HEAD has not moved.
A pause, an adopt hold, an open front task or a standing anchor change seen before the script starts
leaves the action released.

The runner writes only its run record and logs, under `.lym/action/` in the Bolt checkout, and never the board.
It has a scope of its own where the host can start one, and ending one subject's processes spares it.
An anchor move waits for live runners.

## Settle

The dobby writes `done` or `failed` from the run record, with the commit, the time and the failure reason.
The board page and the hub view show them; the README shows them for a failed action, since it lists no done one.
A recorded outcome wins over a runner that is gone.
A runner that is gone or never claimed its run with no outcome on record, and a run started on another machine,
settle as `failed`.
A dead runner's leftover script is ended before that.
Nothing runs a failed action again until someone releases it.
`lym board prune` keeps a done action for 7 days after it settled.

## Design decisions

- The land lock and the parent lock are held through the whole script, so the commit on record is the one the script saw.
- A pause frees both locks before the script starts, so a waiting runner cannot keep a hub pause from being confirmed.
- The waits and prime effects of batten's `Land` row moved to `battenshed.PrimeWaits` and
  `internal/battencli/primeeffects.go`, shared by the row and the runner.
- There is no verb that stops a running action; `timeout_min` bounds the script.
- The run record is read tolerantly: an unknown field is ignored and a missing one is unset,
  since the runner may be the old build and the dobby that settles the run the new one.

## Tests

`TestActionFlow_OverOneHub` in `internal/actioncli` walks actions over one real hub fixture:
from release to `done` once the dependency is done, with a landing held off meanwhile;
a pause, an anchor change or a front task during the lock wait;
a dead runner's stray script;
and scripts that fail, time out or move HEAD.

## Check by hand

- Check that an anchor change cannot end or strand a waiting runner:
  `moveAnchor` in `internal/fabriccli/anchor.go` and `readStanding` in `internal/actioncli/hub.go`.
- Check that a runner which claims its run between the two record reads is not settled as `failed`:
  `Run.observe` in `internal/actionengine/record.go`.
- Check that the running action is still settled on ticks that do not schedule,
  bar those under an adopt hold or an anchor change, which skip it on purpose:
  `daemon.tick` and `daemon.settleActionStep` in `internal/dobbyengine`.
- These changed tests in `cmd/lym` have not been run:
  - `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`:
    `go test -run '^(TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor|TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$' ./cmd/lym`
  - `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`:
    `LYM_TEST_TIER=1 go test -run '^TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain$' ./cmd/lym`

## Merge danger

**Door:** one-way
**Blast radius:** landings

The board gains `action_*` entry fields and writes the action statuses `running`, `done` and `failed`,
and a script that has run may have changed things outside the hub; a revert undoes neither.
A runner that misbehaves holds the locks that landings into the prime's branch, every `Land` row of the hub,
a hub pause and hibernate wait for.
