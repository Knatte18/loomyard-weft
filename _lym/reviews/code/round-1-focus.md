---
round: 1
focus:
  - "internal/gatecli/child.go and child_unix.go: setpriority runs after the shell has started. Settle whether a process the shell forks around that call can keep nice 0, and whether TestRunTierStartsItsShellAtLowPriorityWithCoreDumpsOff can read the nice value before the call has run."
  - "internal/gatecli/child.go: lowerGroupPriority(handle.Record().PGID). Settle whether PGID is the shell's own process group on every start path, the memory-capped one included, and whether it can ever be zero or the gate verb's own group."
  - "Whether a per-process nice of 10 gives interactive programs the CPU as the board entry expects, given how the gate's child tree is placed on Linux (cgroup or systemd scope on the memory-capped path, scheduler autogroup per session). Check this against the claims in doc.go, the code comments and the change description."
  - "Coverage of the board entry's 'every gate tier run, and the test binaries it spawns': find every path in the repository by which a gate run starts a command or test binary, and settle whether each gets both the low priority and the zero core limit. Check also that agent sessions and lym daemons started from inside such a tree are meant to keep, and do keep, normal priority."
  - "child_unix.go and child_windows.go: newShellChild. Settle whether prefixing 'ulimit -c 0; ' changes behaviour for any configured tier or build command (exit status, shell exec of the last command, signal delivery, command text shown or recorded), and whether the Windows SysProcAttr survives what runTiedChild and the process-tying code set on it later."
---

Seed focus for round 1, drawn from the board entry under the record's `## Goal` and the shape of the diff.
