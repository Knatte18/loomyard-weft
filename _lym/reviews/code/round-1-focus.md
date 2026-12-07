---
round: 1
focus:
  - "internal/farmserve/runner.go, crash report copy: does the copy run on every way a run ends with a crashed runtime (non-zero command, timeout, cancel, a later command not run), and what happens on a glob, open or read failure, a symlink or non-regular file matching the pattern, many reports, and the 256 KiB cut, given the run's code controls the temp directory?"
  - "internal/farmserve/runner.go and internal/gatecli/farmattempt.go: does the copied report, written into the run's output, disturb anything that reads that output or the log, such as test result parsing, output limits, frame sizes or exit classification?"
  - "internal/farmserve/dotnet.go: do the runtime settings leave a report and no dump for every .NET process of a run, with a dump name that matches the glob, and do they override or get overridden by other run settings as intended?"
  - "Answer key: does a .NET farm run ending on exit 134 keep the runtime crash output and name it in its result, including the path where the gate reruns the tier on this machine?"
  - "internal/farmwire: with RunResult gaining a field and ProtocolVersion changing, can RunResult.CrashReports push the result past its frame limit, and do the change description's Merge danger door and blast radius hold against the diff?"
  - "Change description and commit messages: do the claims about observed behaviour and what the tests pin hold against the diff?"
---
Seeded from the decision record's `No test seam` entry, which scopes the task to crash diagnostics, and the diff's file list.
