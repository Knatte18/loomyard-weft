# docs/research: report C# gates on the farm with new NuGet packages

Adds `docs/research/csharp-farm-trial.md` and its entry in the research index.
The report answers whether the gates of real C# runs work on the farm, also when a run adds or changes NuGet packages.
No code changes.

They do.
Four runs in the C# sandbox hub landed with their gates sent to Septim.
They covered an ordinary package with dependencies, one with a native Linux library, one that generates code at build time,
and a move to central package versions with lock files.
Each kind restored offline there and passed its tests.

Direct gate calls showed that a failing test and a compile error are reported from the farm with their cause.
A package missing from the hub's machine is refused by name, and the `dotnet restore` the refusal asks for clears it.

The report describes five faults, worst first, each with its place in the code:

- A landing gate that rewrites `packages.lock.json` halts the run.
- A gate told to use the farm runs on the hub's machine, and passes, when a project is not restored.
- A gate on the hub's machine leaves on the SDK check that an earlier study ties to the `Internal CLR error` crash.
  That crash happened once here, and the gate's own rerun passed.
- Every restore on the farm takes about 6 s, most likely for a vulnerability audit that cannot reach nuget.org.
- A failed build on the farm reports only its last error.

Choices a reviewer should know:

- `Microsoft.Extensions.Caching.Memory` stands in for `MathNet.Numerics`, which has no dependencies on .NET 6 or later.
- A fifth direct call repeats the refused one after the restore, to show that the refusal's way forward works.
- The time spent sending and the packages sent are missing for every call, since no `lym` verb reports them.

`cmd/lym/researchpreamble_test.go`, which checks the preamble and the index entry, was not run by hand.

## Merge danger

**Door:** two-way
**Blast radius:** docs
