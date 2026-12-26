# Hold a WSL farm's CPUs in Linux too and stop false CPU cost findings

Tests held to fewer CPUs than Linux counts cost far more CPU seconds, with unchanged process and git call counts.
A Windows CPU rule on a WSL farm made runs fail on a CPU rise that no code change caused.
Gaming mode holds a farm on the Windows side alone too, so it would do the same.

In a hand trial on the code before this change, with WSL held to 16 of 32 CPUs on Windows,
a whole test run cost 1596 to 1776 CPU seconds, sharing the farm with small runs for part of that time.
With Linux also held by hand it cost 639 to 664, and unheld the same tests cost 750 to 770.

**Holding the farm**

- The Windows host script also sets `AllowedCPUs` on the farm user's systemd slice to as many CPUs.
  It lifts the hold when gaming mode or the script ends.
- This needs one `wsl.exe` command as root.
  The check in `lymnet/peerengine` that the script starts nothing else as another user admits that exact command.
- A starting script also lifts a hold that a killed one left, and so replaces a limit set on that slice by hand.
- `WindowsSetupRevision` rises to 8, so a farm set up earlier is asked to run the Windows script again.

**Sizing runs**

Each lease names the CPUs the farm's runs may use then, and `{parallel}` and `GOMAXPROCS` take that number.
A `gate.farm.tier_parallel` entry still wins.

**Judging CPU seconds**

This also covers limits the change does not set, such as another tool's rule on Windows.

- Run records hold the farm's CPUs, and CPU baselines hold their number in `cpu_counts`.
- A run on a farm seen to be held, or with another number of CPUs than its baseline's, has no CPU time judged.
  A held farm also sets no CPU baseline.
- A CPU time measured with another known number of CPUs replaces the baseline's, even when it is higher.
- On a farm in WSL, or one where either number is unknown, a CPU rise fails a run only beside a rise of processes,
  git calls or tmux servers.
  Alone it passes with a notice.
  A run on the caller's own machine is judged on its CPU time alone, as before.

The new wire fields may be left out or dropped, so `ProtocolVersion` stays.

**A timed-out farm run**

The farm server now gives a runner 30 seconds to start before its commands' timeout counts against it.
A slow start on few CPUs could otherwise end a run with no result instead of its timeout.

## To check

- The PowerShell and systemd steps of the hold have not been run on a Windows machine.
  Check that the hold follows gaming mode on and off, and that a restarted script lifts a hold left by a killed one.
- `foldCPU` in `internal/gateslot/baseline.go` must store a CPU count only with the CPU time it was measured with,
  so that a kept time never takes a later measurement's count.
- No test covers these cases:
  the repeated mark of the rises left once `confirmed` in `internal/gatecli/ratchet.go` splits off the CPU rise,
  a CPU rise from a loaded machine that it splits off the same way,
  and a failed CPU reading after a run (`runCommands` in `lymnet/farmserve/runsession.go`).

## Merge danger

**Door:** one-way
**Blast radius:** farm

A revert does not restore CPU baselines that were replaced, or remove the Windows script a farm machine has installed.
