---
round: 1
focus:
  - "lymnet/farmserve: the pool is resized from `Policy.Pool(now)` at admission and Hello. Trace the scheduler and settle whether runs already queued get the slots back when gaming mode ends or its report expires with no new admission or Hello, and what a resize below the held slots does to running and queued runs."
  - "lymnet/peerengine/windowshost.go, `Update-Preference` and `Set-Preference`: settle whether the preferred CPUs stay correct across the state changes: `vmmemWSL` restarted or appearing late, the list emptied while on, the window closed or the feed killed by `Stop-Feeder` while a preference is held, and a failed set that is retried."
  - "lymnet/peerengine/windowshost.go, feed loop and `Get-Playing`/`Send-Playing`: settle whether the reports keep the three-minute report alive and end it as the record describes, including the first pass before any settings are read, a stopped distribution, a failing `wsl.exe` call, and the empty-program argument as Windows PowerShell passes it to a native program."
  - "lymnet/peerengine/windowshost.go and windowssetup.go: the host script grew and now crosses in three variables. Settle whether each `set` line and the encoded install command stay within what cmd reads, and whether anything checks that bound."
  - "`lym farm gaming` (farmserve/modes.go, peerengine/gaming.go `ReportGaming`): the script runs it as the user in `{user}`. Settle whether that user can write the peer record and policy the serving process and the farm window read, and whether a record write each minute disturbs other writers or wakeups (compare pattern/PATTERN-daemon-wakeups.md and pattern/PATTERN-peer-join.md with the code)."
  - "Scope against the record's `Check first` section: settle what evidence the diff or commits give that setting and clearing CPU sets on `vmmemWSL` as administrator was shown on Septim, and check the C# `CpuPreference` declarations (structure offsets, access right, CPU numbering as `lym peer gaming --cpus` documents it)."
  - "internal/peercli/gaming.go and cli.go: settle whether the verb's refusals, output and help match what the code does, including a change on a machine whose Windows script is older than revision 6 and the grant refusal under a strand."
---

Seed pass: nothing has been judged yet. The entries come from a first read of the code diff against the decision record.
The docs and PATTERN files were not read in this pass.
