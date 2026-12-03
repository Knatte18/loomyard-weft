# Fixing code review round 2: the .NET farm test skips on the farm

`lym gate test --tier 1 ./internal/gatecli -- -run <test>` placed the tier on the farm, which has no `dotnet` on `PATH`.
The .NET farm test skipped and the call exited 0, so it took a second run with `--host local` to exercise the fix.
Earlier steps of this run hit the same thing.
