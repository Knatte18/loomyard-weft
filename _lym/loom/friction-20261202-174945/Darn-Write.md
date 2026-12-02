# Adding a read-only pull request call for lym pr review

PATTERN-github-auth's index line names only who may open, reopen, merge or close a pull request, so a read-only `Head` call on `internal/pullrequest` looked allowed.
`cmd/lym/ghguard_test.go` refuses any import of `internal/pullrequest` outside its allowlist, reads included.
I found it only after committing the call, and reverted that commit to read GitHub through `githubclient` directly.
The index line or the background could say that the import itself is guarded.
