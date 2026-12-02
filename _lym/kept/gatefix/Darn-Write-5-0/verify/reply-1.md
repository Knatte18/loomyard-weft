Fixed every comment the report lists, in one commit (`fix: break the account-pick comments at sentence boundaries and under the line limit`).

- Each wrapped break is now one sentence per line.
- Each over-long line is split at a sentence boundary or shortened.
- The files are `dobbyengine/loop.go`, `shuttleengine/accountkeeper.go`, `doc.go` and `engine.go`, plus `claudeengine/` `accountenv.go`, `accountrow.go`, `accountswitch.go`, `claudeengine.go`, `doc.go`, `resume.go` and the three test files.
- Only comments changed.

`lym gate test --gate darn-write` passes: tier1 failed 0, guard tier0 failed 0.

Nothing was left unfixed.
