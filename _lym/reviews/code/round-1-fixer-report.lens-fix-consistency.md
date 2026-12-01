```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix change set against its surroundings.

1. **LOW**: `_lym/landing/summary.md`, `## What changes`, the pattern bullet. It still says the pattern "now says when a gitrepo local read runs git: where go-git lacks the mode, or where its walk grows with the history". That reads as the full set of reasons, which is the overclaim F2 removed from the pattern. The bullet in `pattern/PATTERN-gitrepo-client-boundary.md` now says "A local read **also** runs git where …".

2. **LOW**: `internal/gitrepo/firstparentreads_integration_test.go`, the doc comment on `TestFirstParentReads`. The file header was updated to name the second, signed repository, but the function comment still says only "walks a main line of root, m1, a merge of a side commit, m2 and m3". The new `ASignedCommitParsesUnderLogShowSignature` subtest builds its own repository and never walks that line.

I found no other disagreement. The summary's before and after figures match the three timed runs. Its `## Tests` bullets match the changed tests, and `internal/gitrepo/doc.go` ("too") now agrees with the pattern bullet.

Outside this lens's scope: `AddedFilesInCommits` (`internal/gitrepo/gitrepo.go`, around line 381) also parses `git log` stdout without `--no-show-signature`. The fix neither touched nor reaches it, and I did not test whether signature lines corrupt its `--format= --name-only -z` output.

Tool calls: none.
