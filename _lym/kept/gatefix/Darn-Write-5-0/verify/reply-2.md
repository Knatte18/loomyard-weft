Fixed the listed failure, `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, in commit ce50d8c4e:

- `internal/creelengine/verbs.go`: moved `UnreadSince` to the new `internal/creelengine/unreadsince.go`, which leaves 1324 lines.
- `internal/beamcli/dobbydeps.go`: moved `agentQuestions` to `dobbycreel.go`, which leaves 1034 lines, and lowered the ratchet entry to 1034.

No new test function or test file.

`lym gate test --gate darn-guards` passes, and `lym loom lint-comments --base 9131518d5` reports nothing.

`lym gate test --gate darn-write` still fails on one test the report does not list, so I left it:

- `TestRun/DevServeKeepsItsOwnPortAndTheDevMarks` in `internal/hubview` (`run_test.go:344`, and with it its parent `TestRun`).
  The failure shows the next dev server's state holding two dev ports, `[34945 35527]`.
  My edits do not touch `internal/hubview`.
  I did not look into its cause or re-run it.

The farm also skipped `TestFarmConnectionsCrossBothWaysOverOneLogin` in `cmd/lym`, since the farm process has `no_new_privs` set.
