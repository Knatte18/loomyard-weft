# PATTERN-github-auth line says importing internal/pullrequest is guarded

The `PATTERN-github-auth` index line in `PATTERN.md` named only who may open, reopen, merge or close a pull request.
`cmd/lym/ghguard_test.go` refuses any import of `internal/pullrequest` outside its allowlist, read-only callers included,
so an author trusting the line added a read-only call and found the refusal only after committing it.

The line now also says that importing `internal/pullrequest` is itself guarded, reads included, outside the guard test's allowlist,
and that a read-only call goes through `githubclient`.

## Design decisions

- The entry has no background file under `pattern/`, so the index line carries the statement.
- The change touches no code and no guard test.

## Merge danger

**Door:** two-way
**Blast radius:** PATTERN.md
