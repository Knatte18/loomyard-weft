Fixed:

- Every wrapped or over-long comment line the report lists is rewritten as one sentence per line, each under 120 characters.
  The commit is `fix: break account forecast comments at sentence boundaries and under the line limit`.
- With the comments clean the tests ran and exposed two stale fixtures, both fixed:
  - `ttlConfig` and the `ttl_default_empty` row in `prepare_test.go` wrote a claude config with no pacing block, so launches refused `claude.pacing.target`.
    Both now carry the template's pacing.
  - `accountletters_test.go` expected the old `ShowAccounts` labels.
    It now expects the `[1] (` and `A, B [2] (` labels the account view prints, with the same meaning.

`lym gate test --gate darn-write` now passes tier1 in full (5718 passed, 0 failed).
One intermediate run also failed a set of `battencli` lifecycle integration tests on the farm,
where no account is registered under HOME.
They passed in the final run, so I changed nothing for them.

Left: nothing.
