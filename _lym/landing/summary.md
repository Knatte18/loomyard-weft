# Set the farm's thread count from its window and show the CPU share live

A WSL farm on a machine that is also used by hand could be held back only by gaming mode,
and only while a listed program ran.
The operator now sets how many of the machine's threads the farm may use at any time,
and the farm window shows how the CPUs are shared right now.

## What changes

- **One thread count, remembered.**
  In the farm window `a`, `t`, `h` and `q` pick every thread, three quarters, half and a quarter,
  and a typed number followed by Enter picks any other count.
  `lym peer gaming --threads <n>` sets the same count, with 0 for every thread.
  The count is stored in the peer record, and a machine where none was chosen keeps every thread.
  It applies to runs already going, on the Windows CPU sets of `vmmemWSL` and on `AllowedCPUs` of the farm user's slice,
  for as long as the farm window is open.
- **The window shows what is read back.**
  It names the remembered count, what gaming mode does to it and for which program,
  the CPUs read back from Windows and the CPUs left to everything else, the thread count in Linux,
  and the threads and run slots in use.
  A `THIS DIFFERS` line, or the cause of a failed read, says when that is not what the farm is to have.
  `lym farm watch` shows the same on a WSL farm, and only the farm window takes keys.
- **Changes arrive at once.**
  The Windows script keeps a `lym farm gaming-follow` process running in the distribution,
  which tells it of a new choice without waiting for its next look.

## Design decisions

- lym picks the CPUs from the cores and last-level caches Windows reports, with no CPU model in the code.
  It takes whole cores from the highest CPU number down and fills one cache group before the next,
  so on 32 threads with two caches of 16, a count of 16 is CPUs 16-31.
  A count that would split a core is stored without that core, and the window and the verb say so.
  `--cpu-order` sets another order of groups.
- Gaming mode keeps its program list and limit, and never gives the farm more threads than its count.
  Its `--cpus` list applies when it names no more CPUs than the count, so it can move the farm to other CPUs.
  A count picked while a listed program runs replaces gaming mode's CPUs until that program ends;
  its slot limit stays.
- Under a strand the window takes no keys and `lym peer gaming` refuses a change.
- Stored `cpus` and `slots` gaming settings keep working with no step by the operator.
- A farm with an earlier Windows script has to run the new one before the window can read the share or act on keys.
  The earlier `lym farm gaming [<program>]` form is still accepted.

## To check by hand

None of the Windows script has run on a Windows machine. On one:

- Run the Windows script again, as `lym peer start` names it, and confirm that it installs and the farm window opens.
  The script is now written through four `cmd` variables instead of three,
  and it compiles new C# that reads cores, caches and CPU sets.
- Press `a`, `t`, `h`, `q` and type a count.
  Within a few seconds, also with a run going, the window should show the chosen CPUs on Windows
  and as many threads in Linux, with no lasting `THIS DIFFERS` line.
  Compare with the CPU sets of `vmmemWSL` and `AllowedCPUs` on the farm user's slice.
- Confirm that the CPUs picked match the machine's CCDs and sibling threads.
- Start a listed program and confirm the farm goes down to gaming mode's CPUs and slots, and back when it ends.
- Pick a count while a listed program runs.
  The pick must take effect without lifting gaming mode's slot limit
  The override is set in `lymnet/peerengine/gaming.go`.
- Restart WSL and Windows, turn the farm on, and confirm the count is in force again.
- Close the farm window and confirm that the CPU preference and the Linux hold are lifted
  and that the `gaming-follow` process ends.

One changed test was not run: `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor` in `cmd/lym`,
whose list of files now includes `lymnet/farmserve/gamingfollow.go`.
Run it with `go test ./cmd/lym -run '^TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor$'`.

## Merge danger

**Door:** one-way
**Blast radius:** farm

A revert leaves a Windows script installed from this change calling `lym farm` forms that the reverted `lym` refuses,
until the script is run again.
