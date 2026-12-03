# Research: a .NET hub's gate tier on the farm against a local run

Adds the study `docs/research/farm-dotnet-live-trial.md` and its entry in the `gate` section of `docs/research/README.md`.
No code changes.

The study ran the fast tier of `lym-csharp`, a .NET 10 solution with 138 fast NUnit tests, on Neve and on Septim's farm.
No farm run ran a test, so it gives no farm figures to compare with the local ones.
It found two faults that come before any warm-tree work on the farm:

- **A tier with `shared_build: true` never reaches the farm, and nothing says so.**
  `farmRoute` refuses the farm to such a tier even under `--host farm`.
  The call ran on Neve, and only the missing `host` in its run record tells it from a local run.
- **On the farm, `dotnet` does not start.**
  A self-building copy of the tier, sent to Septim, failed with exit 127 and `sh: 1: dotnet: Permission denied`.
  It failed the same way cold and warm.
  The cold run sent the tree in 2.14 s and 13 NuGet packages, and the warm run sent nothing new in under 1 ms.
  The cause on Septim was not traced.

Locally the same tests passed 138 of 138 in every run:
tier0 took a 2.4 s shared build and 1.8 s of tests once warm,
and the self-building tier took 18.7 s in all.

## Design decisions

- The fast tier was measured, not the slow one, since it is the hub's default gate tier and the cheaper one.
- The self-building tier2 in `lym-csharp` was added to that hub's configuration, outside this repository, after the first farm call stayed local.
  Its local run is the baseline the farm runs would have been compared against.
- The report leaves the warm-tree question open and names the two faults as what must be fixed first.

## Merge danger

**Door:** two-way
**Blast radius:** docs
