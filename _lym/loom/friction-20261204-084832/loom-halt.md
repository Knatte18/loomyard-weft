loom halted blocked at Darn-Write

```
# Stopped: no farm build time for .NET to justify a warm working tree Keeping one warm .NET working tree per hub on the farm, with its `obj/` and `bin/` directories, was to be built only if a measured farm run showed that the build dominates its wall time. No farm run has yet reached the build, so that time cannot be measured, and this change makes no edit. ## What was measured The C# trial hub, `lym-csharp`, was measured at its current checkout on Neve. Its fast tests (`Category!=Slow`) run as `dotnet test LymCsharp.sln`, which restores and builds within one command, against the farm on Septim, which was connected. | Run | Ran on | Wall | Transfer | Packages sent | Result | |---|---|---|---|---|---| | Farm | Septim | 13.3 s | 1.90 s | 13 | exit 1, restore failed, no test ran | | Local rerun after the farm failure | Neve | 11.4 s | — | — | 138 of 138 passed | | Local, earlier the same morning | Neve | 9.1 s | — | — | 138 of 138 passed | On the farm, `dotnet` now starts, since the farm installs `libunwind8` and `libicu-dev` for a .NET caller. Restore then splits: - the four `src/` projects restored from the sent packages in 0.40 to 0.41 s each; - the three `tests/` projects failed after 6.1 s each with `NU1301: Unable to load the service index for source https://api.nuget.org/v3/index.json`, `Resource temporarily unavailable (api.nuget.org:443)`. A run on the farm has loopback networking only, so a restore that needs a package absent from the sent set cannot complete. The test projects therefore need some package that the 13 sent did not cover. Every later farm run of the same tree stops at the same step, so a second, warm farm run would yield no build time either and was not made. The farm run's output read as a resource shortage because of the `Resource temporarily unavailable` text, and the run was repeated on Neve as an environment error. That repeat is the 11.4 s local row. A missing package is not an error that a rerun clears. ## Way forward 1. Make the test projects restore on the farm:    find which packages their restore asks the network for, and send those beside the others. 2. Stop reading NuGet's `NU1301` network failure as a resource shortage that a rerun clears. 3. Then measure the farm run cold and warm, with restore, build and test time apart.    Build the warm tree only if the build dominates the warm run's wall time. The local figures already bound the gain: the whole local run, restore and build included, takes 9 to 11 s on an up-to-date tree. ## Merge danger **Door:** two-way **Blast radius:** none
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-dotnet-warm-tree/.lym/logs/trace-20261204T083550Z-6acfa8e45a6d6bee-1908621.log

history:
- Preflight / done / 2026-12-04T08:35:48Z
- Record-Write / done / 2026-12-04T08:35:49Z
- Drift-Baseline / skipped / 2026-12-04T08:35:51Z
- Drift-Await / skipped / 2026-12-04T08:35:51Z
- Drift-Expect / skipped / 2026-12-04T08:35:51Z
- Darn-Write / stuck / 2026-12-04T08:39:02Z
