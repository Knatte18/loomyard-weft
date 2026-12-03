Fixed every finding in the report, in commit `22f4a174c`.
Only comments changed.

- Wrapped breaks, rewritten as one sentence per line: `overviewaccounts.go:30`, `accountkeeper.go:223`, `accountroom.go:45`, `accountroom_test.go:40`, `claudeengine/doc.go:161` and `:164`, `claudeengine/launchroom.go:148`.
- Over-long lines, split into shorter sentences: `accountroom.go:2`, `claudeengine/accountverbs.go:273`, `claudeengine/launchroom.go:57`.

`lym gate test --gate darn-write` exited 0 after the edits.
Nothing left unfixed.
