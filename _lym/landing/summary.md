# No warm .NET working tree on the farm: no farm build time to justify one

Keeping one warm .NET working tree per hub on the farm, with its `obj/` and `bin/` directories,
was to be built only if a measured farm run showed that the build dominates its wall time.
No farm run of a .NET test suite gets as far as the build yet, so that time cannot be measured.
This change therefore builds no warm tree and edits no file.

## What was measured

The C# trial hub, `lym-csharp`, was measured at its current checkout on Neve.
Its normal fast test run (`Category!=Slow`) uses `--no-build` after a separate shared build,
and a shared build does not run on the farm.
The measurement therefore used a manual variant, `dotnet test LymCsharp.sln` with the same filter,
which restores and builds within one command.
The farm was on Septim.

| Run | Ran on | Wall | Transfer | Packages sent | Result |
|---|---|---|---|---|---|
| Farm | Septim | 13.3 s | 1.90 s | 13 | exit 1, restore failed, no test ran |
| Local, automatic rerun of the farm run | Neve | 11.4 s | — | — | 138 of 138 passed |
| Local, earlier the same morning | Neve | 9.1 s | — | — | 138 of 138 passed |

The `resource temporarily unavailable` text in the farm run's output matched the resource-shortage markers (`shortageMarkers`).
The failure was therefore classed as an environment error that a rerun clears,
and the same call ran again on Neve and exited 0.

On the farm, `dotnet` now starts, since the farm installs `libunwind8` and `libicu-dev` for a .NET caller.
Restore then splits:

- the four `src/` projects, which reference no package, restored in 0.40 to 0.41 s each;
- the three `tests/` projects failed after 6.1 s each with
  `NU1301: Unable to load the service index for source https://api.nuget.org/v3/index.json`,
  `Resource temporarily unavailable (api.nuget.org:443)`.

A run on the farm has loopback networking only, so a restore that needs a package absent from the sent set cannot complete.
The test projects' direct references (Microsoft.NET.Test.Sdk 17.14.1, NUnit 4.3.2, NUnit3TestAdapter 5.0.0)
are all among the 13 sent, yet their restore reached for the feed.
Which package or file it found missing is not known.
A warm farm run was not made: a farm run of the same tree stops at that step, so it would give no build time either.

## Design decisions

- The warm tree is not built.
  The farm's restore of the test projects fails first, and fixing it is a separate change.
  That fix's own proof run on the farm gives the .NET farm time from which a warm tree can be judged.
- On Neve the whole local run takes 9 to 11 s, and both local runs had restore already up to date.
  How much of a farm run a warm tree would save stays unmeasured until a farm run reaches the build.
- Classing the farm's `NU1301` failure as a resource shortage is wrong:
  a rerun on the farm does not give the restore the network or the file it lacks.
  Reading it as a restore failure is also a separate change.

## To check by hand

- Check that the local figures are not read as a bound on a warm tree's gain,
  since no farm cold or warm build time was measured.

## Merge danger

**Door:** two-way
**Blast radius:** none
