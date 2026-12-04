# Research: a .NET hub's tier2 restores offline on the farm and passes

Adds `docs/research/farm-csharp-offline-proof.md` and its entry in `docs/research/README.md`.
No code changes.

The study records the proof that a .NET hub's test projects restore offline on a farm,
now that the hub sends the lowest version each NuGet dependency range admits.
It ran `lym gate test --all --tier 2` twice on the `lym-csharp` hub, once locally as the reference and once on Septim's farm.

| Host | Discovered | Passed | Failed | Wall |
|---|---|---|---|---|
| Neve (local) | 138 | 138 | 0 | 11.8 s |
| Septim (farm) | 138 | 138 | 0 | 14.0 s |

The farm restore hit no `NU1301`; its only NuGet diagnostics were `NU1900` audit warnings, which show nuget.org was unreachable.
An earlier farm call, made before the hub sent lowest versions, failed the test projects' restore with `NU1301`.
The later call sent one package the earlier call did not, `Microsoft.TestPlatform.ObjectModel@17.12.0`.
No package the hub leaves out was found, so no change to the hub follows.

## Design decisions

- The study reports the first call separately: it ran on Neve because no farm was connected, so it serves as the local reference.
  The farm figure comes from a second call made once Septim connected.
- The study claims no more than the run records show.
  Wall times are not compared as test speed: the farm run restores and builds, while the local run found every project up to date.
- The README entry is marked open, since nothing yet acts on the study.

## To check by hand

- The report's claim that `Microsoft.TestPlatform.ObjectModel@17.12.0` was the package the earlier farm call lacked
  rests on comparing the two runs' `sent_dependencies`.
  No run restored without that package under the new binary, so the report says the diagnosis is only fitted, not confirmed.
  Check that the wording in the section "The package the change adds" claims no more than that.

## Merge danger

**Door:** two-way
**Blast radius:** docs
