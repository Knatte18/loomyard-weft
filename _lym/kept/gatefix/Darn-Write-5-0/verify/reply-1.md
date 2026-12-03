Fixed every line the report names, in commit `7c0f5daa5` (comment text only):

- `internal/gatefixer/fixture_test.go`: the wrapped file comment and the over-long comments on `newLimitFixture`, `claudeReadingEngine` and `usageLimitCaseDir`.
- `internal/gatefixer/testmain_test.go`: both over-long lines.
- `internal/shuttleengine/claudeengine/corpus_test.go`: the over-long `corpusUsageLimit` comment and the wrapped `checkCorpusUsageLimit` comment.
- `internal/shuttleengine/claudeengine/doc.go`: the wrapped replay-corpus paragraph.
- `internal/testkit/accountkit/accountkit.go`: the wrapped `SeedHome` comment.

`lym gate test --gate darn-write` after the fix exits 0 with no failed test. No failure is left.
