```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes through one concrete input, failure cases included.

**Cases run**
- **`testcost.KernelCounts.Add`**: correct. Both nil gives nil, nil plus x gives x, and x plus y sums each field.
- **`testcost.KernelCounts.Lower`**: correct. Both nil gives nil. A nil baseline with a measured value takes the measured counts; a baseline with a nil measurement keeps the baseline. Two non-nil values take the lower of each field: {900,40} and {700,50} give {700,40}.
- **`testcost.Cost.Add`**: correct. `Kernel` is summed through the nil-safe `Add`.
- **`gateslot.lowerCounts`**: correct. Kernel counts follow `Lower`, and an old record with no `kernel` key decodes as nil, so it takes the first measurement and never pins zero. The sleep and integer counts are unchanged.
- **`kernelCounts`, `/proc/self/io` unreadable**: correct. It returns nil, as documented.
- **`kernelCounts`, normal `rchar: 123\n` lines**: correct. The cut on `:` and the trim parse the value. A line with no colon or a value that is not a number is skipped and reads as 0.
- **`kernelCounts`, `getrusage` result**: correct. The build's faults and switches are subtracted, with a floor of 0.
- **`discountBuildKernel`**: correct. On Linux `SysUsage` is a `*syscall.Rusage` that includes the build's own waited children, which matches what `RUSAGE_CHILDREN` gained when the build was waited for. The `!ok` branch returns.
- **`startReaping`, no `/proc/&lt;pid&gt;/task/&lt;pid&gt;/children`**: correct. `Do` returns, `subreaper` stays false and so does `reaping`.
- **`startReaping`, `prctl` fails**: correct. The signal subscription is stopped, a message goes to stderr and the binary is no subreaper.
- **`startReaping`, second call**: correct. `Do` is skipped and `reaping` is set again from `subreaper`.
- **`startReaping`, `Start` with the git counter uncounted**: correct. It is never called, as the `!m.uncounted` guard in `Start` shows.
- **`reapAdoptedOrphans`, `reaping` false**: correct. It returns.
- **`reapAdoptedOrphans`, no child exited**: correct. `waitid` with `WNOHANG` leaves `Signo` at 0, or fails with `ECHILD` when there are no children, and the pass returns.
- **`reapAdoptedOrphans`, a test's unwaited zombie plus an exited orphan**: correct.
  - The `WNOWAIT` probe consumes nothing.
  - The pass reads the main thread's children list, which holds only the orphan, and reaps it.
  - The test's zombie is a child of another thread and is left alone.
- **`reapAdoptedOrphans`, an orphan exiting during a pass**: correct. The `SIGCHLD` channel has a buffer of 1 and is empty while a pass runs, so the exit queues a second pass.
- **`stopReaping` at `Report`**: correct.
  - It reaps the orphans that have exited, then clears `reaping`, all before `Snapshot` writes the line.
  - Orphans that exit later, such as the tmux servers the sweep kills, stay zombies.
  - `leftovers` in `tmuxkit.go:285` skips them, since a zombie has no readable argv, cwd or exe.
- **`init` `LockOSThread` and the threads that fork**:
  - The main goroutine stays on the main thread, and nothing on it forks between `Start` and `Report`: `runCheckingGitEntries` and `snapshotProcesses` only read `/proc`.
  - `proc/tied_linux.go` and `verifyrun/run.go` lock a thread, but they wait for the child before unlocking, so that child is never handed to the main thread while unwaited.
  - Correct.
- **`processState`**:
  - Unreadable stat file: returns 0. Correct.
  - Normal stat line: returns the byte two places after the last `)`. Correct.
  - Truncated stat line: the guard `end+2 &gt;= len` returns 0. Correct.
- **`mainThreadChildren`**: correct. It builds `/proc/&lt;pid&gt;/task/&lt;pid&gt;/children`.
- **`checkKernelCounts` (Linux test)**:
  - The pipe arrives in the orphan as file descriptor 3, and the orphan's stdout and stderr go to `/dev/null`, so `Output` returns once the shell exits.
  - The orphan is blocked until it is released, so `FindProcess` finds it alive.
  - `dd` adds 8 MiB to both read and write bytes. The binary's own polling of `/proc` stays far below that within the minute deadline, so neither assertion can pass without the orphan being reaped and counted.
  - The late child's `Wait` succeeds only if the kit left it alone.
  - Correct.
- **`checkKernelCounts` (other platforms)**: correct. It asserts nil.

**Findings**

None.

**Tool calls**
1. `tmuxkit` `runCheckingGitEntries` and `snapshotProcesses`: to check whether the main goroutine forks during the measurement. My context held only `Main`.
2. The `tmuxkit` sweep, liveness checks and `LockOSThread` sites: to find who judges processes alive after `Report`, and which goroutines lock a thread that could exit.
3. `afterRun`, `sweep` and `killServer` in `tmuxkit.go`, `proc/tied_linux.go` and `verifyrun/run.go`: to see whether zombies left after `Report` or a locked thread that exits could break a `Wait`.
4. `leftovers` in `tmuxkit.go`: to confirm that zombies left after `Report` are not taken for leftover processes.

I created no throwaway repository.
