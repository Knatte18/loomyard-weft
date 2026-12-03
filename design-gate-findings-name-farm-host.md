# Gate names the farm host and keeps missing-tool skips off green

`gate-findings-name-farm-host` · Task · bug, gate, farm, dotnet, loom · running · Code-Burler-Review

Bundles two farm-placement findings in the gate: the output does not name the host that ran a tier, and a farm host that lacks a tool a test needs passes the tier green.

## Seen: a farm host without dotnet passes .NET tests green (issue #387)

`lym gate test --tier 1 ./internal/gatecli -- -run <test>`, run on .NET-building tests, placed the tier on a farm host that has no `dotnet` on `PATH`.
The tests skipped with "dotnet is not on PATH" and the call exited 0.
The only sign in the gate's own output was `skipped 2` in its summary line.
The output did not name the host; only the run record's `host` field showed where the tier ran.
The next call then carried the skipped pass as green, so running the test took `--host local --no-carry`.
Separate sessions of one run hit this: the `Darn-Write` step and two code-review fix rounds.
A fixer or reviewer who reads the exit code takes the changed test as verified although it never ran.

Provenance: task `farm-dotnet-nuget-fixture`, notes `Darn-Write.md`, `burler-code-r1.md`, `burler-code-r2.md`.

## Seen: gate findings do not say a tier ran on the farm (issue #385)

Darn-Write's verify gate ran `lym gate test --wait --gate darn-write --stop-on-fail`, and the tier ran on a farm host.
`TestRunnerNamespacesAndMounts`, `TestRunnerMode/.../TheProcessCap` and `TestFarmRunGetsTheModulesItLacks/AModuleTheCallerCannotGetRunsTheTierHere` failed there,
and the cold fixer could not reproduce them with per-package runs on the local machine, where they pass in full.
The `gate test:` lines of the failing run's log, and the findings handed to the fixer, named no host;
the fixer inferred the farm from `/srv/lf/` paths in test output.
The failures spent gate attempts and fixer spawns on the way to a `blocked` halt.

Provenance: task slug `farm-language-seam`, note `loom-halt.md`.

## What to do

- Name the host that ran each tier in the `gate test:` summary and failure report, so the gate findings carry it.
- Give the way to repeat a run on that host (`--host farm`) in the findings, or have the gate's rerun of the failed tests and the fixer's reproduction use the same host.
- Match farm placement to the host tools a test needs, or rerun locally a test that skipped on the farm for a missing tool.
- Report missing-tool skips with their reason and a `--host local` hint, and never carry a pass as green when its tests skipped for a tool the chosen host lacks.
- Make lym's own farm tests pass, or skip with a stated reason, when the suite itself runs inside a farm run.
