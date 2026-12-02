# PATTERN-github-auth index line hides that importing internal/pullrequest is guarded

`pattern-github-auth-guard-line` · Task · enhancement, pattern, landing, git · running · Friction-Reflect

Imported from [issue #368](https://github.com/Knatte18/loomyard/issues/368).

A Darn-Write agent adding a read-only pull request call (a `Head` call on `internal/pullrequest`) for `lym pr review` read the `PATTERN-github-auth` index line, which names only who may open, reopen, merge or close a pull request. A read-only call looked allowed.

`cmd/lym/ghguard_test.go` refuses any import of `internal/pullrequest` outside its allowlist, reads included. The agent found this only after committing the call, and reverted the commit to read GitHub through `githubclient` directly.

This is abnormal: the index line understates the guard, so an agent trusting it loses a commit cycle. Fix: make the `PATTERN-github-auth` index line or its background state that the import itself is guarded, not only the mutating operations.

Provenance: task `pr-review-pair-verb`, note `Darn-Write.md`.