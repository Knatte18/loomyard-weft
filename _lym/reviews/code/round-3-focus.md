---
round: 3
focus:
  - "lymnet/farmserve/runner_integration_linux_test.go#TestRunnerMode: an arbiter ruled that the subtest TheInitReapsAnOrphanOfTheCommand, removed in bd32b873c27fe844edb8432f522f37333620cc5f..HEAD, be restored. Is it back, and does it still check that the runner init (reapUntil in lymnet/farmserve/namespace_linux.go) reaps an orphan of the command?"
  - "lymnet/farmserve/findtoolchain_test.go#TestFindToolchain: the same ruling requires a check that findToolchain (lymnet/farmserve/runner.go) refuses an empty go version with no go program on PATH, the refusal holding `no go program` and the searched directory. Is it there, and is its use of t.Setenv free of any parallel test or parent?"
  - "lymnet/farmserve/serve_test.go#TestRun: the same ruling requires a check that server.join (lymnet/farmserve/serve.go) refuses with `the farm server is ending` both when the server is draining and when it is closed. Are both cases checked?"
  - "Commit messages in bd32b873c27fe844edb8432f522f37333620cc5f..HEAD: the ruling requires the commit restoring those checks to carry corrected trailers, `Loosened-Check: TestRunnerMode` naming the restored orphan subtest and the TestFindToolchain row as holders, and `Loosened-Check: TestHandoff` naming TestRun's drain subtest and the new join subtest, without amending earlier commits. Do the trailers match the tree?"
---
