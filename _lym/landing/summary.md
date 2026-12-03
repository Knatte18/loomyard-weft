# loomcli: fix flaky RecordSeedStuck resume smoke test

`TestRecordSeedStuck_ResumeRunsDiscussion` in `internal/loomcli` decoded the combined stdout and stderr of `lym loom resume` as one JSON envelope.
A resume that logged a warning to stderr, such as for a status pane it could not give a memory cap or could not restore,
failed the decode although the verb succeeded.
Whether such a warning appears depends on the host and on process timing, which made the test flaky.

The test now decodes the envelope from stdout alone and prints stderr only in failure messages.
Only test code and test support change.

## Design

- `internal/testkit/lymbin` gains `RunWithEnvSplit`, which works like `RunWithEnv` but returns stdout and stderr apart.
- The existing runners and the new one share one helper, `runInto`.
  The existing runners pass it a single buffer for both streams, so they still return combined output in the order written.
  On a timeout, the split runner's error text holds stdout followed by stderr.
- `TestRun_PassesTheEnvironment` is renamed to `TestRun_PassesTheEnvironmentAndCapturesOutput`.
  Its helper process now writes a log line to stderr, and the test checks both the combined and the split output.

## Merge danger

**Door:** two-way
**Blast radius:** tests
