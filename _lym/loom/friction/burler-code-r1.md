# Fixing code review round 1: .NET fixture tests skip on the farm

The first gate run over the changed .NET tests was routed to the farm (`septim` in its run record),
whose test process finds no `dotnet` on `PATH`.
Both .NET fixture tests skipped and the gate answered exit 0, with only `skipped 2` in its summary line.
A fixer or reviewer who reads the exit code alone takes the changed test as verified.
Rerunning with `--host local` ran them.
