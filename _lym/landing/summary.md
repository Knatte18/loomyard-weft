# Give a WSL farm a gaming mode with its own list of programs

On a farm machine that is also used for games, most games run well beside a farm on every core, but some do not.
A fixed limit on the farm's cores would slow every run, also while no one plays.
Gaming mode limits the farm only while a listed program, or a program under a listed folder, runs on the Windows host.

The farm machine sets it for itself, and it covers a WSL farm with a farm user:

```
lym peer gaming --program game.exe --program 'D:\Games' --cpus 16-31 --slots 1
```

While gaming mode is on, the farm prefers the CPUs in `--cpus` and offers at most `--slots` run slots.
Runs that already hold a slot finish, and `lym farm watch` names the program that has gaming mode on.
An empty list, the default, turns it off.
`docs/gate-farm.md` describes the settings.

A farm set up earlier needs its Windows script run again.
The script's revision rises to 6 on every WSL machine that has one, also one that is no farm.

## Design

- The Windows script behind the `Farm on-off` shortcut does the detection, since the distribution sees no Windows program.
  It works only while the farm window is open, looks every 5 seconds, and with an empty list looks at nothing.
- The CPUs are a preference set with `SetProcessDefaultCpuSets` on `vmmemWSL`, so WSL needs no restart.
  They hold for every WSL distribution of the machine.
  Another tool with a CPU rule on `vmmemWSL`, such as Process Lasso, overrides them.
- The script reports to the new mode `lym farm gaming`, which stores the report in the peer record and the policy.
  Only `Policy.Pool` lowers the slot count, so the recorded pool stays as it is.
- A report counts for three minutes, so the slots come back by themselves when the script is gone.
- A new report alone neither restarts peer discovery nor resets the backoff for starting the farm server.

## To check by hand

No automated test runs the script's PowerShell and C#.
On a Windows farm, after removing any Process Lasso rule on `vmmemWSL`:

- Start a listed program, and see that the farm keeps to the chosen CPUs, offers fewer slots and names the program.
- Stop it, and see that every CPU and the slots come back.
- Close the farm window while gaming mode is on, and see that every CPU comes back.

Also check these two points:

- The gaming report must not reset the peer service's backoff:
  see `RunPeerService` and `differsInGamingReportAlone` in `lymnet/farmserve/peerservice.go`.
  No test covers this.
- `lym peer gaming` must not accept a change on a WSL machine that is no farm:
  see `runGaming` in `internal/peercli/gaming.go`.
  A subtest of `TestPeerVerbs` covers this refusal.

## Merge danger

**Door:** two-way
**Blast radius:** farm
