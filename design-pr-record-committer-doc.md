# Fix the doc comment on pullRequestRecordCommitter: inside a tent it commits and skips only the push

`pr-record-committer-doc` · Task · bug, landing · starting · Worktree-Create

## Seen

The doc comment on `pullRequestRecordCommitter` in `internal/loomcli/landingdeps.go` says the function commits and pushes nothing inside a tent.
The function commits there and skips only the push (598567aa0, its To check by hand section).

## Idea

Rewrite the comment to say what the function does inside a tent.