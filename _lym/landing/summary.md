# No warm .NET working tree on the farm: no farm build time to justify one

Keeping one warm .NET working tree per hub on the farm, with its `obj/` and `bin/` directories, was to be built only if a measured farm run showed that the build dominates its wall time.
No farm run of a .NET test suite reaches the build yet, so that time cannot be measured.
This change therefore builds no warm tree and edits no file.

## What was measured

The C# trial hub, `lym-csharp`, was measured at its current checkout on Neve.
Its fast tests (`Category!=Slow`) run as `dotnet test LymCsharp.sln`, which restores and builds within one command, against the farm on Septim.

| Run | Ran on | Wall | Transfer | Packages sent | Result |
|---|---|---|---|---|---|
| Farm | Septim | 13.3 s | 1.90 s | 13 | exit 1, restore failed, no test ran |
| Local, after the farm failure | Neve | 11.4 s | — | — | 138 of 138 passed |
| Local, earlier the same morning | Neve | 9.1 s | — | — | 138 of 138 passed |

On the farm, `dotnet` now starts, since the farm installs `libunwind8` and `libicu-dev` for a .NET caller.
Restore then splits:

- the four `src/` projects restored from the sent packages in 0.40 to 0.41 s each;
- the three `tests/` projects failed after 6.1 s each with `NU1301: Unable to load the service index for source https://api.nuget.org/v3/index.json`, `Resource temporarily unavailable (api.nuget.org:443)`.

A run on the farm has loopback networking only, so a restore that needs a package absent from the sent set cannot complete.
The test projects need some package that the 13 sent did not cover.
Every farm run of the same tree stops at that step, so a warm farm run would give no build time either and was not made.

## Design decisions

- The warm tree is not built.
  The farm's restore of the test projects fails first, and fixing it is a separate change;
  that fix's own proof run on the farm gives the .NET farm time from which a warm tree can be judged.
- The local figures bound the gain: the whole local run, restore and build included, takes 9 to 11 s on an up-to-date tree.
- The farm's `NU1301` output reads as a resource shortage because of its `Resource temporarily unavailable` text,
  but a missing package is not an error that a rerun clears.
  Reading it as a restore failure is also a separate change.

## Merge danger

**Door:** two-way
**Blast radius:** none
