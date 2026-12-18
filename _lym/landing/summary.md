# Dobby gets its own memory scope; the orch watcher restarts a dead one

A dobby started from the orch's pane ran inside that pane's systemd scope.
The pane's 8 GiB `memory.max` then counted the dobby and every `batten run` pass it started.
With ten runs going, the scope reached its cap and the kernel's OOM killer ended the prime's dobby with three of its passes.
Nothing started it again: runs already going landed, but no landed run was cleared and no released task started,
and the orch watcher raised nothing because it read only the orch session.

## What changes

**The dobby moves into its own scope.**
Once a dobby holds its lock, it moves its own process into a transient user scope named `lym-dobby-<pid>.scope`,
through the same `proc.CapProcessMemory` the agent panes use.
The scope's memory is capped at the new `beam.dobby_memory_max_mib` (default 16384, 0 for no cap), with no swap.
Every pass the dobby starts from then on joins that scope, so neither the dobby nor its passes count against the cap of the pane or shell that ran `beam start`.
A re-exec finds itself already in its scope and stays there.
A host with no user bus or no systemd logs that at Info and runs the dobby where it started, as panes do;
any other failure also leaves the dobby where it runs, with a Warn and a line in `dobby.log` naming the cause.
The move happens in `dobbyengine.Run` through a new `Deps.Confine` seam.
`beamcli` wires that seam to `confineDobby`, and leaves it nil in a test binary, which runs its dobby in process.

**The dobby's log says why the one before it ended.**
The state record gains `cgroup`, the cgroup the dobby runs in.
A fresh start reads the current boot's kernel journal for the cgroup its predecessor recorded, through a new `Deps.OOMKills` seam wired to `proc.OOMKillsInCgroup`.
When an OOM kill there names the predecessor's pid, it writes `the previous dobby, pid N, was ended by the kernel's OOM killer in <cgroup>` to `dobby.log`.
`proc.ProcessCgroup` is new, so the wiring can tell a process already in its scope.

**The prime's orch watcher starts a dead dobby again.**
`orchengine.WatchDobby` runs on a goroutine of its own beside the watcher loop of the prime's orch, started and stopped in `orchcli`'s `watch` verb.
Once a minute it reads whether the prime's dobby holds its lock.
A dobby gone at two reads in a row is brought up through `orchcli.BeamUpWorktree`, once per absence.
The orch is then told once, as the DOBBY program, either that the dobby was started again or why the start failed.
A dobby gone again before it reads live is not started again; the orch is told once more, naming `dobby.log`.
A line that fails to post is retried after the next read.

## Design decisions

- **Two reads before a start.** A dobby re-exec'd onto a new binary leaves its lock free for a moment.
  A single read could start a second dobby that wins the lock from the re-exec, so the check waits for a second read a minute later.
- **One start per absence.** A dobby that stops on an error at once would otherwise be restarted every two minutes.
  After one start the check only tells the orch, and starts again only after the dobby has read live.
- **The start goes through `BeamUpWorktree`.** A dobby comes up only with its orch, through `BeamUp`, never through `EnsureLive` alone.
  With the orch and the watcher both live, `BeamUp` finds the orch running and starts the dobby, as `beam start` would.
  The start refuses where `beam start` refuses, for an owner on another machine or a standing anchor change, and the orch is told that refusal.
- **The prime only.** The incident and the requirement concern the prime's dobby.
  A beam's dobby has deliberate down states: its own landing hold, and a root-driven beam that runs none.
  So a beam's watcher checks nothing.
- **A deliberate stop is not fought.** `beam stop` removes the orch strand before it ends the dobby, so the watcher exits before the dobby goes;
  a hub stop takes the orchs down the same way.
- **`beam.dobby_memory_max_mib` is a machine key.** It bounds memory the hub's worktrees share on one machine, as `beam.hub_max_runs` does,
  so it opens to the machine override and stays closed to the local layer.
  Each dobby reads its own worktree's value at its start.
  The default of 16 GiB leaves room for about fifty passes at the 300 MB each one took in the incident.
- **The orch line is signed DOBBY, not ORCHWATCH.** It goes out through `NotifyOrchAt`, the route `beam start` already uses for a refused dobby start.
  The watcher's own creel client is left to the cycle machine.
- `PATTERN-daemon-wakeups` lists the new once-a-minute check among the unbounded waits.

## Tests

- `dobbyengine`'s `TestRun_LockOwnerAndWakeups` gains a case.
  A fresh start must ask `Confine` for the configured cap in bytes and read the journal of the predecessor's pane scope.
  It must log the OOM kill of the predecessor's pid, ignoring another killed pid, and record its own scope in the state record.
- `orchengine`'s new `TestWatchDobby` drives the check over scripted lock reads.
  It covers a live dobby, a single missed read, a start, a dobby gone again, a failed start, a second absence, and a post retried after a failure.
- The config tests take the new key's default and its machine classification.

## Merge danger

**Door:** two-way
**Blast radius:** dobby
