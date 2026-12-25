# Give a WSL farm a gaming mode with its own list of programs

On a farm machine that is also used for games, some games do not run well beside a farm on every core.
A fixed limit on the farm's cores would slow every run, also while no one plays.
A WSL farm now keeps to chosen CPUs and offers fewer run slots only while a listed program runs.

The operator sets it on the farm machine:

```
lym peer gaming --program game.exe --program 'D:\Games' --cpus 16-31 --slots 1
```

- `--program` names a program, or a folder for every program under it. The flags of one call replace the list.
- `--cpus` are the CPUs the farm prefers meanwhile; empty means every CPU.
- `--slots` is the most run slots it offers meanwhile; 0 changes nothing.

`lym peer gaming` alone shows the settings and the program that has gaming mode on.
With an empty list nothing is watched and no CPU preference is set.
Runs that hold a slot when gaming mode starts finish.
The farm window says `Gaming mode is on, since game.exe runs.`

`farm.ps1`, the script behind the shortcut `Farm on-off`, does the watching while the farm window is open.
It looks at the running programs every 5 seconds and sets the CPUs with `SetProcessDefaultCpuSets` on `vmmemWSL`.
It reports to the new mode `lym farm gaming`, which answers with the settings.
The Windows script's revision rises to 6, so `lym peer start` names it as lacking until the operator has run it again.

## Design decisions

- The settings lie in the farm machine's peer record, beside the pool of run slots.
  The script reads them each minute, so a change needs no new run of the Windows script.
- The report travels to the farm server through the policy it already rereads, and `Policy.Pool` applies the lower count.
  Gaming mode never raises the pool, and the recorded pool stays as it is, so the RAM root keeps its size.
- A report that gaming mode is on counts for three minutes, and the script repeats it each minute.
  A script that is killed therefore leaves no pool lowered.
- The script sets the CPU preference at a change only, and does nothing against another program's rule.
  A tool such as Process Lasso with a CPU rule on `vmmemWSL` overrides it, which `docs/gate-farm.md` says.
- `lym peer gaming` refuses a change on a machine that is no WSL farm with a farm user, since no script there could keep it.
  It also refuses one under a lym strand, as `lym peer slots` does.
- The host script now passes through three variables of the Windows script instead of two,
  since cmd reads at most 8191 characters of a line.

`TestPeerVerbs` in `internal/peercli` has one new subtest, on the `gaming` verb and the pool while a listed program runs.
No test of the package covered that area.

## Checked on Windows

On a Windows 10.0.26300 machine with PowerShell 5.1, run as administrator:

- setting and clearing the preference on `vmmemWSL` both succeed.
  Under 32 busy loops in WSL, CPUs 0-7 ran at 100 % and the others at 0-14 % after a set to 0-7,
  until Process Lasso's own rule took over again.
  After the clear all 32 CPUs ran at 100 %;
- the rendered `farm.ps1` parses with no error, and its gaming functions did what they should,
  with a stand-in for WSL's answer.
  One look at the running programs took 51 ms.

## To check by hand

These need the build on a farm machine, with its Windows script run again
and any other program's CPU rule on `vmmemWSL` removed:

- the shortcut still turns the farm on and off;
- with a listed program started, the farm keeps to the chosen CPUs within seconds, and still does after some minutes;
- `lym farm gaming` answers the script: `lym peer gaming` shows the program as `running`,
  and `%ProgramData%\lymfarm\farm.log` gets no new error;
- the farm offers the lower slot count while the program runs, and its own count again after it has ended;
- the farm window names the program, and the line goes once the program has ended.

## Merge danger

A revert does not take the new `farm.ps1` off a machine that ran the new Windows script,
and the reverted `lym` does not ask for its own script, since the recorded revision 6 is higher than its 5.
That `farm.ps1` then logs one error, sets no CPUs, and still turns the farm on and off.

**Door:** one-way
**Blast radius:** farm
