# Study why dotnet aborts with an internal CLR error in .NET fixture tests

Adds the study `docs/research/dotnet-clr-crash-cause.md` and its entry in the research index, under `gate`.
It changes no code.

Since 2026-12-06 the SDK's `dotnet` has aborted with `Internal CLR error. (0x80131506)`, exit 134, in the repository's .NET fixture tests.
The study finds the strongest candidate cause and the change it would take.
It does not prove the cause, because no run reproduced the crash.

## Findings

- The gate run logs hold 24 crashes from 2026-12-06 to 2026-12-08.
  22 happened in a `dotnet test` that a farm server, started by `internal/gatecli`'s farm .NET tests, ran.
  2 happened in a local `dotnet` run, in `TestGateTest_DotnetFixture` and `TestGateRedFirst_Dotnet`.
- All three crashes that left a runtime crash report have the same crashing thread.
  It is in the SDK's background workload update check (`WorkloadManifestUpdater.BackgroundUpdateAdvertisingManifestsAsync`).
  Several thread-pool threads throw from `NuGetPackageDownloader.GetLatestPackageVersion` at once,
  and the JIT is compiling on two of them when the runtime raises `ExecutionEngineException`.
- A farm run gets a fresh `HOME` and loopback-only networking.
  So the SDK finds no update-check sentinel and runs the check on every command, and every lookup in it fails.
- The .NET runtime and SDK on the machine have not changed since 2026-11-12.
  The crashes start when the farm began running `dotnet test` often:
  `60e98a509` stopped the farm .NET test from skipping when `dotnet` failed on its shared-memory directory.
- The study set memory caps, temp folders, the environment, the core-dump limit, test parallelism and the farm's seccomp filter against the crashes.
  None of them explains the crashes beyond the workload check.

## Proposed change

Set `DOTNET_CLI_WORKLOAD_UPDATE_NOTIFY_DISABLE=1` in `dotnetSDKToolchain.settings` in `internal/farmserve/dotnet.go`,
and in the env lists of the local .NET fixture tests.
The before figure to judge it by is 22 crashes against 165 runs of the farm .NET packages test from 2026-12-06 to 2026-12-08.

## Reproduction

Each fixture test ran five times alone, the red-first .NET fixture test and the farm .NET fixture test, with 0 crashes.
Five direct `dotnet build` runs of a small class library ran with a fresh home and no network,
three without the setting and two with it, with 0 crashes.
At the logged crash rate, 0 in 5 has a probability of about 0.5, so the result neither confirms nor counts against the candidate.

## Design decisions

- The study commits only its report, as the task asked for no fix.
- The two local crashes have no crash report, and the sentinel's access time shows the check was not due for one of them.
  The study leaves them as an open point and proposes capturing crash reports in local fixture runs.

## Merge danger

**Door:** two-way
**Blast radius:** docs
