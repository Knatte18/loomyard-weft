# gate test places .NET tests on a farm host without dotnet; the skip passes and is carried as green

`gate-farm-host-lacks-dotnet` · Note · bug, gate, farm, dotnet

Imported from [issue #387](https://github.com/Knatte18/loomyard/issues/387).

## What happened

`lym gate test --tier 1 ./internal/gatecli -- -run <test>`, run on .NET-building tests, placed the tier on a farm host that has no `dotnet` on `PATH`.
The tests skipped with "dotnet is not on PATH" and the call exited 0.
The only sign in the gate's own output was `skipped 2` in its summary line (observed on one such run).
The output did not name the host; only the run record's `host` field showed where the tier ran.
The next call then carried the skipped pass as green, so running the test took `--host local --no-carry`.
Separate sessions of one run hit this: the `Darn-Write` step and two code-review fix rounds.

## Why it is abnormal

A fixer or reviewer who reads the exit code takes the changed test as verified although it never ran.
Farm placement does not account for a host tool the test needs, nothing hints that `--host local` is needed,
and carry then preserves the unverified result.

## What to do

- Match placement to the host tools a test needs, or rerun locally a test that skipped on the farm for a missing tool.
- Name the host in the gate's output, and report missing-tool skips with their reason and a `--host local` hint.
- Do not carry a pass as green when its tests skipped for a tool the chosen host lacks.

Provenance: task `farm-dotnet-nuget-fixture`, notes `Darn-Write.md`, `burler-code-r1.md`, `burler-code-r2.md`.
