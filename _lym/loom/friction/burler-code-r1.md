# Fixing code review round 1: gate friction

The tier1 gate on the farm twice killed the `cmd/lym` test binary at the 4096 MB memory limit while the C# fixture compile ran.
The same tree passed with `--host local`.
The farm machine also lacks the Landlock ABI, so the host git tests this task turns on skip there without failing the run.

The first gate also failed on a test-only function an earlier commit of the branch had left, outside any review finding.
