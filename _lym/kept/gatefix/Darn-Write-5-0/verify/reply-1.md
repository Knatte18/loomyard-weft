# Gate fixer reply

## Fixed

- `TestHubDobbyDeps_TickFlow/WaitReminderSeams` (`internal/beamcli/dobbydeps_integration_test.go`), commit `9e289b3ba`.
  The test wrote away records under `ly:` orch names, but the test hub's shortname is `tst`, so the lookup found none.
  All orch names in the test now use `hubforge.TestShortname`; the assertions and the product code are unchanged.
  The test passes in tier1.

## Left

`lym gate test --gate darn-write` still fails in tier1 on two budget findings that the report does not list and that my edit did not cause, since it adds no test.
No test failed in that run.

- `internal/slackcli`: 70 tests, past the merge base's 67.
- `internal/slackengine`: 331 tests, past the merge base's 330.

Clearing them needs a choice between folding tests into broader ones and `lym gate baseline raise <package> --reason <why>`.
