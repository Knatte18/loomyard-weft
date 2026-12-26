```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, running each changed function and branch on concrete inputs.

**List (function or branch, case run, result)**

`lymnet/peerengine/windowshost.go`
- `Set-LinuxCpus`, count 1 (`--cpus 0`): gives `0-0`. Correct.
- `Set-LinuxCpus`, count 0: gives the online list. Correct.
- `Set-LinuxCpus`, non-zero exit: throws, and `linux` stays unset. Correct.
- `Set-LinuxCpus`, distribution not running: returns silently and the caller records the hold as set. In practice the feed ends or is replaced with the farm window, so I found no lasting effect.
- `Update-LinuxCpus`, `held` is null (no CPUs ever set): returns. Correct.
- `Update-LinuxCpus`, first call with `held=''`: `'' -eq $null` is false, so a stale hold is cleared. Correct.
- `Update-LinuxCpus`, failed set: retried each minute. If the game ends first, `''` equals `linux`, so nothing is left to lift. Correct.
- `Update-LinuxCpus`, failed lift, then the game starts again: `linux` still equals the wanted list, and the hold is still on. Correct.
- New feed after a kill, with the CPU or program list emptied in between: **not correct (F4)**.
- Feed end with `linux` non-empty: lifts the hold. Correct.

`lymnet/peerengine/gaming.go`
- `ParseCPUs`: only the name and message changed. `""` gives none, `0-31` gives 32. Correct.

`lymnet/farmserve`
- `readCPUs`, unheld 32/32 and held 16/32: correct.
- `readCPUs`, unreadable or malformed file: error, logged, zero CPUs. Correct.
- `currentCPUs` on another OS, `noCPUs`, nil `Options.CPUs`: zero CPUs. Correct.
- `answerLease`: a grant names the CPUs. A refusal and a failed directory name none. Correct.
- `runCommands`, 32 then 16: gives 16/32. Correct.
- `runCommands`, 16 then 32: keeps 16. Correct.
- `runCommands`, first reading fails: stays unknown. Correct.
- `runCommands`, held first reading and failed second: **not correct (F5)**.
- Overdue allowance, timeout 1 s and grace 1 s:
  - The commands' own limit is 2 s from their start (`runner.go:240`).
  - The old bound was 3 s from the runner's start, so a start over 1 s lost the result. It is now 33 s.
  - The test's caller deadline is 63 s. The production setup allowance of 2 min also covers it. Correct.

`lymnet/farmwire`
- `CPUs.Held`: zero gives false, 16/32 true, 32/32 false. Correct.

`internal/gatecli`
- `farmThreads`: an answer with zero CPUs falls back to `threads`; 16 beats 32. Correct.
- `cpuBasis`, all branches (no baseline, held, own machine, either count unknown, counts differ, WSL, native equal): correct on its inputs. F1 feeds it a wrong count.
- `countRose`: nil gives false; sleep alone gives false. Correct.
- `overruns`, lone or beside a count, and `cpuFactor` 0: correct.
- `confirmed`, nil or void re-run: unchanged overrun. Correct.
- `confirmed`, re-run within its allowance: CPU rise dropped. Correct.
- `confirmed`, git calls cleared and CPU lone: returned as lone. Correct.
- `confirmed`, git calls cleared, sleep repeated, CPU lone: **not correct (F2)**.
- `confirmed`, git calls cleared and CPU repeated on a loaded local machine: **not correct (F3)**.
- `checkCosts`, notices sorted and lone rises left out of the cleared line: correct.
- `judgeCosts`, `budgetRerun`, `addMeasurement`: farm facts are carried through. Correct.

`internal/gateslot/baseline.go`
- `foldPackage`, held farm with no baseline: counts only. Correct.
- `foldCPU`, no CPU time yet, another known count, lower with the same count, lower with an unknown count (drops the count): correct.
- `foldCPU`, kept time with no count and a higher measurement with a count: **not correct (F1)**.
- `withEntry`, nil map: correct.

**Findings**

**F1. MEDIUM, design: `internal/gateslot/baseline.go:327`**
- Summary: `foldCPU` gives a kept CPU time the CPU count of a different measurement.
- Case: the stored time is 6 s with no count, as every baseline from before this change is. A landing then measures 20 s with 24 CPUs.
  - `lowered` is false, so 6 s and its `CPUSource` stay, but line 328 stores count 24.
  - The pair now says 6 s was measured with 24 CPUs, which nobody measured.
- Effect: on a native farm with 24 CPUs, `cpuBasis` (`internal/gatecli/ratchet.go:51-60`) moves from `cpuBesideCount` to `cpuAlone`. A CPU rise alone then fails the run against a baseline of unknown CPUs. The decision record allows that only when the farm had the baseline's CPUs.
- The field's own doc (`baseline.go:55`) is also false for such an entry.
- Fix: leave the count unset until a measurement replaces the time, or replace time, source and count together.

**F2. LOW, design: `internal/gatecli/ratchet.go:262-286`**
- Summary: a CPU rise that is later removed as lone still marks the finding as not repeated.
- Case: a WSL farm where git calls, sleep seconds and CPU rose. In the re-run the git calls clear, and sleep and CPU rise again.
  - `secondLone` is set, so `cpuStands` sets `repeated=false`. The CPU rise is then removed at lines 278-283.
  - The finding holds sleep seconds alone, which the re-run did repeat, yet `Repeated` is false.
- Effect: `CostFindingLine` (`internal/gateslot/budgetrecord.go:293-296`) says the re-run "could not measure every rise again", which is wrong.
- Fix: compute `repeated` from the rises left after the lone split.

**F3. LOW, design: `internal/gatecli/ratchet.go:272-284`**
- Summary: the loaded split runs before the lone split, so a lone CPU rise can be recorded as unconfirmed.
- Case: the first run is on a WSL farm with git calls and CPU up. The re-run falls back to this machine, which has a CPU baseline and is at least half busy. Git calls clear and CPU is over again.
  - The CPU rise goes to `loaded`, so the lone split finds nothing.
- Effect: the rise lands in `CostUnconfirmed`, and the run's pass is not carried (`budgetdoc.go`). By the function's own doc (line 240) it should pass as a lone notice.
- Fix: do the lone split first, or move loaded CPU rises to lone when no count's rise is left.

**F4. LOW, design: `lymnet/peerengine/windowshost.go:259` and `:269`**
- Summary: a hold left by a killed feed is never lifted when gaming's CPUs or programs were emptied before the next feed starts.
- Case: a game holds Linux to 16 CPUs. `farm.ps1 on` runs `Stop-Feeder`, a forced kill with no cleanup (line 183). The settings now name no CPUs.
  - In the new feed `held` is null and `settings.cpus.Count` is 0, so `Update-Preference` never sets `held`.
  - `Update-LinuxCpus` returns on null.
- Effect: the farm stays at 16 CPUs until the distribution stops. Its runs then count as held, so none sets a CPU baseline. The Windows preference already had this gap, but the Linux hold is new.
- Fix: have a new feed's first round clear the Linux hold whatever the settings say.

**F5. NIT, design: `lymnet/farmserve/runsession.go:412`**
- Summary: a failed second CPU reading erases a held first one.
- Case: the first reading is 16/32 and the second fails, giving zero. `0 < 16` replaces the reading with the zero CPUs, which are not `Held()`. The run's CPU time can then set a baseline (`baseline.go:289`).
- This needs a failed read of `/sys` or the affinity call, so it is unlikely.
- Fix: ignore an ending reading whose `Allowed` is 0.

**Tool calls:** none. No throwaway repository was created.
