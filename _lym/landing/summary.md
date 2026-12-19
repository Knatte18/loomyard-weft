# Fold a Go driver's step loop into its process; trim the start heap

A Go-driven run kept three processes beside its step child: `lym loom drive`, the loop's keeper and the loop process.
The keeper and the driver did nothing but wait on the loop.
Every waiting process also held what lym loads at start for as long as it waited,
and nothing measured that floor or showed what it was made of.

## What changes

**The step loop runs in the driver.**
A loop spec with `InProcess` set makes the `--until-stop` waiter run a loop it starts in its own process,
with no keeper and no loop process.
`lym loom drive` sets it except on Windows, since the driver is itself a detached process of the run,
which the run's ends signal as they would the loop.
A Go-driven run now has the driver and its step child where it had the driver, the keeper, the loop and the step child.
On Windows the driver keeps its keeper and loop process:
a teardown there ends a loop only through the loop's named job, and releasing that job ends whatever process holds it.

- The in-process loop marks its start in the loop log, as a spawn does, so a later dead-loop stop finds its lines.
- It runs no `OnStart` hook, so the driver's process record keeps its driver role.
- The waiter's beat is rewritten every poll ceiling while the loop steps, so readers of the beat still see a live waiter.
- A panic outside the stepping is recovered and marked in the loop log as the exit of the loop's process,
  so the waiter reports the loop as one gone without an envelope, as it did for a crashed loop process.
- A panic of the child watch's goroutine, which runs the loop's hooks, gets the same mark and now ends the driver.
  A panic of the child wait or the signal watcher ends the driver unmarked.
- A terminating signal is still marked in the loop log and re-raised, and it now ends the driver along with the loop.
  The next driver's dead-loop stop reads the mark, as before.
- A loop the driver finds already running, such as one an older build spawned, is still adopted and waited on.

**The hub view's templates are built at first use.**
Every lym process parsed all of `internal/hubview`'s HTML templates and built its markdown renderer as its packages loaded.
Each template set and the renderer are now built at their first use and kept.
A process that serves no page no longer holds them.

**A start heap report.**
A command carrying the waiting-process annotation, run with `LYM_START_HEAP_REPORT=<file>`,
writes a JSON report there once the root pre-run is done, and exits 0 without running its verb.
The report holds the heap in use and still live after two collections, the runtime's memory from the system,
the process's anonymous memory from `/proc/self/smaps_rollup`, and a heap profile.

`TestWaitingProcesses_StartHeapStaysWithinBudget` in `cmd/lym` is a new test.
It runs every command the annotation marks, the `gate` ones included, to its report.
It fails one that writes no report or holds more than 8 MiB of heap in use.
It runs one command again under `GODEBUG=memprofilerate=1` and logs that command's live heap by package.
Every waiting command loads the same packages at start, so one profile covers them all.

The waiter tests' envelope-currency table in `internal/shedverbs` gets rows for a fresh in-process loop.
They check that nothing is spawned, no start hook runs and the loop log opens with the loop's starting mark,
and that a panic in the loop's exit hook is reported as a gone loop.

## Figures

Live heap at start by package, under a profile rate of one byte, for every waiting command:

| | Live heap at start | `internal/hubview`'s share |
|---|---|---|
| Before | 2,993–3,010 KiB | 549–550 KiB, the largest single package |
| After | about 2,450 KiB | none |

The other top shares after the change: the runtime 376 KiB, `regexp/syntax` 132 KiB, `internal/gatecli` 128 KiB,
goldmark's `util` 107 KiB, `internal/boardcli` 80 KiB and `internal/loomcli` 79 KiB.

After the change, unprofiled, each waiting command holds 7.8–8.6 MB of anonymous memory
and 4.0–4.6 MB of heap in use at start.
A one-byte profile rate inflates the anonymous memory,
so the before run, which was profiled throughout, gives no comparable anonymous figure.

Per Go-driven run, the processes that only wait:

| | Processes | Memory |
|---|---|---|
| Before, live | `loom drive`, the keeper, the loop, `loom checklist` | 48–56 MB anonymous together |
| After, at start from the test | `loom drive`, `loom checklist` | 8.2 and 8.3 MB anonymous, about 16.5 MB together |

The two rows are different measures: the before row is grown processes on a live machine,
and the after row is the start floor.
The start figures leave out what a module's pre-run loads, such as loom's arming.

The before figures were taken on one machine from the installed binary,
before an earlier change bounded the object cache and lowered the heap growth target of waiting processes,
so they do not describe the build this change starts from:

| Process, before | Anonymous memory |
|---|---|
| `loom drive`, `loom checklist` | 12–13 MB each |
| `loom step --until-stop`, waiter and detached keeper | 12–15 MB each |
| waiting `loom step` | 167–227 MB each; one was at 43 MB |
| `beam dobby` | 264 MB |
| `loom pusher` for the board worktree | 299 MB |
| `creel hook-wait` | 9 MB |

A Go driver's keeper and loop were not measured on their own.
The 48–56 MB total assumes each weighed what a `loom step --until-stop` process did.

A run's step child and each agent session's `lym creel hook-wait` come on top of both totals.
After the change the step child starts at 8.0 MB, and `creel hook-wait` at 8.4 MB.

## Design decisions

- Only the Go driver runs its loop in process.
  batten's driver runs inside the dobby, whose one process holds several runs.
  A loop there would register the dobby's pid as a run's loop, so an end of that run's processes would end the dobby.
  The prompt-driven waiter keeps the keeper too.
  That waiter is an agent's shell call that can end at any time,
  and only the keeper, as the loop's parent, can read how the loop process ended.
- The in-process loop's child step is tied to the driver, where it was tied to the loop process.
  A driver ends only between steps on a hand-over to a newer build, so no step in flight is lost to that.
  A kill of the driver now ends the step in flight, which the next driver's dead-loop stop reports as before.
- `lym loom checklist` is not folded.
  It waits for no other process: it is the pane process of the loom-status strand, which redraws from the run's files,
  and no waiting lym process owns that pane.
- `lym creel hook-wait` is not folded.
  It waits on the daemon for mail, and the agent engine's idle hook reads its exit code and standard error
  to wake the session, so it has to be the process that hook starts; no lym process already waits in that place.
- The start heap report exits from the root pre-run.
  It measures what a waiting process holds once its packages are loaded and the root pre-run is done,
  before its module's pre-run, such as loom's arming, and its verb.
  It needs no hub or worktree.
  The heap a process grows while it works, such as a waiting step, the dobby or the pusher,
  needs live runs on an installed binary.
  It is not measured here.

## To check

- Once this change is installed, measure the anonymous memory of a waiting `loom step`, the dobby, the pusher
  and all of one Go-driven run's processes, and compare them with the before figures above.
- Nothing was run on Windows.
  Check there that a Go-driven run still spawns the keeper and loop, and that a teardown ends them.
- `lym loom checklist` and `lym creel hook-wait` stay separate processes.
  Check that the reasons under Design decisions justify leaving both unfolded.
- In `internal/shedverbs/loop.go`, the goroutines that wait on the child and watch for signals are started plainly,
  so a panic in either ends the driver with no mark in the loop log.
  Check that this is acceptable for a loop that runs in the driver.
- In `runLoopInProcess` (`internal/shedverbs/loopwait.go`), only the recovery of a panic on the loop's own goroutine
  has a test.
  The mark-and-raise-again path for a panic of the child watch's goroutine has none, so check it by reading.
- The package-level `regexp.MustCompile` values of `internal/gatecli` and `internal/boardcli` stay built at load.
  Both packages' whole shares of the live heap come to about 200 KiB, of which the patterns are only a part.
  Check that leaving them is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** loom
