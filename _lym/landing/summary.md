# Research: a .NET hub's tier2 restores offline on the farm and passes

Adds `docs/research/farm-csharp-offline-proof.md` and its index entry in `docs/research/README.md`.

The report proves that `83c515604` works.
That commit made the hub send the lowest version each NuGet dependency range admits.
It records lym-csharp's tier2 (`Category!=Slow`) at its commit `93bbb45`, run on Septim's farm and on Neve,
with a `lym` built from `68436b76c`:

| Host | Discovered | Passed | Failed | Wall |
|---|---|---|---|---|
| Neve (local) | 138 | 138 | 0 | 11.8 s |
| Septim (farm) | 138 | 138 | 0 | 14.0 s |

On the farm, the three test projects restored offline with no `NU1301`.
The sent packages include `Microsoft.TestPlatform.ObjectModel@17.12.0`, the lower bound that `Microsoft.Testing.Extensions.VSTestBridge` 1.5.3 names.
That version is absent from the assets file's libraries, because `Microsoft.NET.Test.Sdk` raises the resolved version to 17.14.1.
The run found no missing package, so the hub's code needs no change.

## Design decisions

- **Local reference.** The first `--host farm` call ran on Neve, because no farm was connected yet.
  Its record serves as the local reference, so no separate `--host local` call was made.
- **Wall times.** The report does not compare them as test speed:
  the farm run includes a restore and build that the local run skipped as up to date.

## Merge danger

**Door:** two-way
**Blast radius:** docs
