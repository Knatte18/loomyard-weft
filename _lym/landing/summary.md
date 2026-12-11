# Fix the doc comment on pullRequestRecordCommitter's tented path

The doc comment on `pullRequestRecordCommitter` in `internal/loomcli/landingdeps.go` said that inside a tent the function commits and pushes nothing.
The code commits the pull request record there and skips only the push, leaving the commit for the pair's next push.
The comment now says that.

## Design decisions

- **No test.** The change rewrites a comment and alters no behaviour, so no test can fail on it before the fix.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
