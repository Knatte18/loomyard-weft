# Record-Seed smoke test reads the resume envelope from stdout alone

`TestRecordSeedStuck_ResumeRunsDiscussion/Tapestry` failed now and then, then passed when run again on the same head.
The failures show `lym loom resume` succeeding, with `{"message":"a Go driver was spawned","ok":true,...}` on stdout,
while the test failed with `... is not one JSON envelope: invalid character 'i' in literal true`.
The test decoded the verb's combined stdout and stderr as one JSON document.
Whenever the verb also logged a warning to stderr, the decode broke.
Two such warnings show up in the failures: a status pane that ran with no memory cap because its scope never became active in time,
and a status pane the resume could not restore.
Whether either appears depends on the host and on process timing, so the test passed or failed with the code unchanged.

## Changes

- `internal/testkit/lymbin` gains `RunWithEnvSplit`, which runs the binary like the existing runners, with the same group kill and timeout,
  and returns stdout and stderr apart.
  The combined runners and the new one share one runner underneath.
  When both streams go to one buffer, it keeps the order the command wrote them in, like `CombinedOutput` did before.
- `TestRecordSeedStuck_ResumeRunsDiscussion` runs its verbs through `RunWithEnvSplit`, decodes the resume envelope from stdout, and prints stderr only in failure messages.
- `TestRun_PassesTheEnvironment` becomes `TestRun_PassesTheEnvironmentAndCapturesOutput`.
  Its echo helper now also writes a log line to stderr, and the test checks that the combined runners return that line before stdout
  and that the split runner keeps it out of stdout.

## Design decisions

- The fix decodes stdout, never "the last line of the output".
  A log line written after the envelope, or a multi-line envelope, would break a last-line rule, but neither can reach stdout.
- No other test in `internal/loomcli` decodes an envelope from a real `lym` subprocess's combined output, so the change stays within this test.
- Older failures of the same subtest in the logs, a `lym loom start` refused by reed, and a resume answering `a Go driver was spawned` where `the run is already running` was expected,
  came from earlier versions of the test.
  The current test waits for the driver before it resumes, which covers the second.
  The first is a tmux session ending while it starts, not a timing dependence of this test.

## Merge danger

**Door:** two-way
**Blast radius:** tests
