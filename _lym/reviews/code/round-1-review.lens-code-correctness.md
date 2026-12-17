```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff; read-only, no files written.

**List: function or branch, case run, result**

| Function / branch | Case run | Result |
|---|---|---|
| `ender.end` notice loop | Two records of one owner; notices written for all of `todo` before `runUnits` sends the first signal | correct |
| `ender.end`, skipped records | Caller, ancestor and spared records get no notice; nor do `stats` errors, unsupported listings or Windows | correct |
| `ender.end`, descendant | A loop below an ended record, registered under another owner | **wrong, F1** |
| `ender.end`, descendant with no record yet | Loop signalled before its `OnStart` registers it | **wrong, F1** |
| `productionEnder.callerArgv` | `os.Args` of the ending verb | correct |
| `writeEndNotice` | `WriteJSON` fails: logged, the end goes on | correct (the mark then falls back to "outside", as F1) |
| `readEndNotice` | File absent, empty or undecodable: false, with a Warn on error | correct |
| `ReadOwnEndNotice` | No start time: the empty string on both the write and the read side | correct |
| `EndNotice.String` | Zero value with `found` false: text discarded by `signalSenderClause` | correct |
| `removeEndNotice`, `Remove`, `lister.list` | Absent files; stale pid; removed after the record; a live process is never pruned | correct |
| `EndProcess` (writes no notice) | An unregistered loop ended by `lym tender reap` | **wrong, F3** |
| `signalSenderClause` | `EndedBy` nil, false, true | correct for what it is told |
| `recordTerminatingSignals` | `arrived` is stored before the notice read; the mark lands before `raise` | correct |
| `loopEndedByLym` | No log, no start mark, an outside mark, a lym mark, another loop's marks | correct |
| `deadLoopStop`, dead loop | Lym mark gives `DeliberateStopCause`; outside mark gives `loop-exited` | correct |
| `deadLoopStop`, teardown mark | Pair session end after `endOwned` | **wrong, F2** |
| `loopExitedEarlyStop` | Fixed `loop-exited`; no notice can exist before registration | consistent, shares F1's gap |
| `loopExitStop` | Busy, failed write, normal: cause reaches error, hook and flag | correct |
| `loopObject.fields` | Flag false: key absent | correct |
| `loomAfterInterrupt` | `loop-ended-by-lym: …`, `watchdog`, empty cause | correct |
| `ClassifyHalt` | blocked + deliberate, failed + deliberate, deliberate without interrupted | correct |
| `loopSpecFor`, `battenLoopSpec` `EndedBy` | Same owner key as each one's `OnStart` | correct |

**Findings**

**F1. BLOCKING, design. `internal/runproc/end.go:269`**
- **Summary:** an end writes notices only beside the records it selected, but it also signals every descendant. A step loop reached as a descendant finds no notice, so it marks lym's own signal as "from a sender outside lym's ends of the run's processes, as the host, the operator or a stray kill" and halts `loop-exited`.
- **Concrete run:**
  1. A dobby, registered under the beam or `HubOwner`, starts `lym batten run <slug>` with `proc.Detach`, which is only setsid, so the pass stays its child (`internal/beamcli/dobbydeps.go`, `spawnPass`).
  2. The batten driver runs the waiter in process (`internal/battencli/drive.go:226`). The waiter spawns the keeper, and the keeper spawns the loop (`loopwait.go` `spawnLoop`, `loopkeeper.go` `keepLoop`). Each is a setsid child of a live parent.
  3. `runproc.EndRole(…, RoleDobby, …)` runs from `internal/orchcli/cli.go:394` or `internal/loomcli/pawlwiring.go:520`.
  4. `planRecords` walks `children[...]` from the dobby and sends SIGTERM to the pass, the keeper and the loop of every slug below it.
  5. The only notice is the dobby's, under the dobby's owner. The loop reads `<slug>/<its pid>-<start>.end`, finds nothing, and records an outside sender.
- **Why it matters:** this one lym action ends the batten loops of several runs at once, the case the goal asks about, and the halt then denies that lym did it.
- **Evidence that descendants are signalled:** `end_test.go`, rows "ending one role leaves the other roles…" (`term pid 73`) and "an owner ended with no spared role…" (`term pid 68`).
- **Same gap, smaller window:** a loop signalled through its keeper's or batten's record before `OnStart` registers it (`loop.go`, `runLoop` arms the signals first and registers after the pid file).
- **Fix direction:** leave a notice every planned member can find, keyed by pid and start time rather than only by the selected record and its owner.

**F2. MEDIUM, design. `internal/shedverbs/loopwait.go:615-618`**
- **Summary:** the teardown branch of `deadLoopStop` keeps `cause := loopExitedCause`, so a pair session end never yields `loop-ended-by-lym` or `deliberate_stop`.
- **Concrete run:**
  1. `endOwnedBeforeSession` ends the loop through `runproc`, and the loop marks the lym end (`internal/pairteardown/teardown.go:349`).
  2. `seizeLoop` then calls `holdLoopLock`, which replaces the pid file with the `TeardownLoopID` record (`teardown.go:359`, `loop.go:82`).
  3. The waiter sees the teardown mark, skips the log read, and reports "interrupted (loop-exited)" without the flag. It also writes that to the status file when it still reads running.
- **Against the fasit:** the record wants a loop lym ended on purpose flagged on the dead-loop envelope. `DeliberateStopCause`'s own comment names a teardown, and the detail text in this branch says the session end stopped the loop.
- **Fix direction:** set the cause to `DeliberateStopCause` in the teardown branch.

**F3. LOW, design. `internal/shedverbs/loop.go:193-196` (`outsideLymMarkText`), with `internal/runproc/end.go` `endProcess`**
- **Summary:** a loop whose `Register` failed runs on unregistered. `lym tender reap` can end such an orphan through `EndProcess`, which writes no notice, so the mark blames the host, the operator or a stray kill for lym's own signal.
- **Evidence:** `internal/tendercli/deps.go:122-124`; `internal/battencli/looparm.go:41-46` (a failed registration is only logged). I did not check the reap's own selection of orphans.
- **Fix direction:** word the clause as "no lym end recorded itself as the sender", or have `EndProcess` leave a notice too.

**Tool calls**
1. `end_test.go` rows 186-300: my context held only the test's world and its tail, and I needed the rows that prove descendants are signalled.
2. `killLoopProcessPlatform` and the `endOwned`/`killLoop` call sites: my context had `killLoop` but not its platform half or its order.
3. `--until-stop` callers and `exec.Command` sites: needed to confirm the driver spawns the keeper in process.
4. `teardown.go` 318-420 and `cancel.go` 75-150: needed to confirm the process end runs before the pid file is replaced.

No throwaway repository was created.
