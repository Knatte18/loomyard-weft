```yaml
lens: code-correctness
outcome: reported
```

Correctness lens: I traced every function and branch the diff adds or changes, with a concrete case for each. Two findings, both MEDIUM; everything else traced correct.

**Per function or branch: the case I ran, and the result**

- `treeStore.joinLease`, `leaveLease`, `discardBroken` and `removeRepository`:
  - **Two leases, the first fails (leases=2):** R1 and R2 are both told of T, and R1's pack is garbage. `broken` is set and only the list is removed. R2 checks T out with no pack from the objects still there, and `markHeld` lists T again. The two leaves then bring leases to 0, so the store is removed and `broken` cleared. Correct.
  - **One lease (leases=1):** a failed checkout removes the store at once. Correct.
  - **New leases keep joining while `broken` is set:** the store is never removed, and failures keep only emptying the list. This matches the doc ("the last lease to end removes it"). A store whose objects are truly corrupt is then reused until the farm goes idle. This is bounded and every failing checkout empties the list, so no finding.
  - **A broken store whose lease count later drops to 1, and that lease fails:** the store is removed and `broken` cleared. Correct.
- **Joins and leaves pairing up, `connection.endLease` with a zero dir:** checked on every exit path below. Each join is matched by exactly one leave.
  - `answerLease` when `newRun` fails: no join, the dir stays zero, so no leave.
  - A cancel before the grant arrives: `cancelRun` calls `endLease` with a zero `run.dir`, which returns early. The cancelled branch of `answerLease` then leaves once.
  - `cancelRun` while a run is under way: it sets `over`, and `endRun` leaves once.
  - Connection teardown: `serveRuns` calls `cancelRun` for every run, which goes through the same paths.
  - `startRun` with a request that does not decode: `cancelRun` leaves once.
- **Can anything remove the store while a lease relies on it:** no.
  - A trim runs only once no run holds slots (`scheduler.grant`, `internal/farmserve/scheduler.go:131-137`).
  - `endLease` leaves before `sched.release`, so a trim never overlaps a joined lease.
  - So the new `MkdirAll` inside `fsx.AtomicWriteBytes` cannot bring back a removed store with a stale list.
- **`treeStore.markHeld` writing through `AtomicWriteBytes`:** the temp file is created in the store dir and renamed over the list. Correct.
- **`resultsFileChunks`:**
  - A FIFO, a link inside the run dir, or a missing file: `Lstat` refuses each before the open. Correct.
  - `tmp` itself replaced by a link inside the root: `Lstat` and `OpenInRoot` resolve it to the same file.
  - `tmp` as an absolute link, or one leading outside: `os.Root` refuses it.
  - The runner is the init of its PID namespace, so no process of the run is left to swap the path after `runCommands`. Correct.
- **`runRelay.receive` and `next` with separate counters:**
  - A worst-case results file is 1024 chunks of about 43.8 KB of base64 JSON each, about 44.8 MB in all. That is under `ResultsBufferBytes` (64 MiB).
  - Output past 8 MiB still cancels the run.
  - `close` zeroes both counters, and `next` takes each frame off the counter of its own type. Correct.
- **`runFarmAttempt`, own-language gathering past its deadline:** it falls back with the bound in the message. When the call's own `ctx` was cancelled, it takes the generic fallback. Correct.
- **`runFarmAttempt`, the extra-language loop past its deadline:** wrong; finding 1 below.
- **`DependencySource.run` under the new deadline:** does not end in every case; finding 2 below.

**Findings**

1. **MEDIUM, design.** `internal/gatecli/farmattempt.go:546-552`: when the deadline passes while another language's archive is gathered, the attempt does not fall back.
   - The error is logged as "this machine cannot send them", with `continue`, which misreports the cause.
   - Every later group then fails at once, and the run goes to the farm without those dependencies.
   - This contradicts the doc comment at `internal/gatecli/farmattempt.go:492-493` ("an attempt that passes the bound falls back") and `internal/gatecli/farmdoc.go` ("an attempt that passes it runs the tier here").
   - Fix: after each extra group's error, check `ctx.Err() == nil && errors.Is(dependencyCtx.Err(), context.DeadlineExceeded)` and return the same fallback as the own-language path.

2. **MEDIUM, design.** `internal/farmlisten/dependencies.go:483-488`: the deadline may never end the gathering when a toolchain program has children.
   - `exec.CommandContext` with `cmd.Output()` and a stderr buffer sets no `cmd.WaitDelay`.
   - At the deadline only the direct child is killed. A grandchild that inherited the stdout or stderr pipe keeps `Wait` blocked until that grandchild exits: for example a `git` that `go mod download` starts for a direct VCS fetch, or a dotnet build-server node.
   - In that case the gate call can still hang while the lease holds the farm's slots, which is the case the fix targets.
   - Fix: set `cmd.WaitDelay`, and optionally `Setpgid` with a group kill in `cmd.Cancel`.

**Tool calls**

1. Read `internal/farmserve/scheduler.go:120-185` and grepped the gatecli farm tree's `Dependencies`: my context did not show when a trim runs relative to granted leases. I needed that to rule out a trim removing a store a lease relies on, and `AtomicWriteBytes` recreating its dir.

I created no throwaway repository.
