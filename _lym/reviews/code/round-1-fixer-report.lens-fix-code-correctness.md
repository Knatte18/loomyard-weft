```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of this round's change set (`logGitServed`, the `internal/gitshim` doc lines, `summary.md`).

no findings

I traced `logGitServed` in `internal/strandbroker/handler.go`:

- **Refusal or decode failure:** `err` is non-nil, so `answer`, which may be nil, is never read.
- **Failed commit:** `err` is nil and `ExitCode` is 1, so the line gets the trimmed `stderr`.
- **Successful run:** `ExitCode` is 0, so the attributes are the same as before.
- **Encode failure:** `err` is non-nil, so `stderr` is skipped.
- **Callers:** the signature is unchanged. The one caller, the deferred closure in `Serve`, reads `answer.Git` when it runs, after `carryOut` has set it.

The `internal/gitshim` change is comment only, and the fix added no test to check.

Further tool calls: none.
