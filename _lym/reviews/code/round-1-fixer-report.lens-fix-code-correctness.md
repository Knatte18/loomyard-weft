```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the F1–F6 change set.

**1. MEDIUM: "a transport failure is returned as it is" holds only for a timeout or stall**

- **Changed text:**
  - `internal/fabricengine/codetipsettle.go`: the `FetchPairTips` and `FetchRecords` docs ("other than on its transport") and the `fetchFailure` doc.
  - `internal/fabriclayout/verbresults.go`: `BoltSkipFetchFailed` ("failed on its transport, or while the remote did not answer").
  - `_lym/landing/summary.md`: "Any failed fetch but a transport failure is classed as local".
- **Evidence:** `gitrepo.Repo.Fetch` (`internal/gitrepo/pull.go`) returns a `*gitexec.GitError` only when `r.run` itself errors, as on a timeout or stall. A non-zero exit becomes a plain `fmt.Errorf` with git's stderr dropped. `gitexec.IsTransportFailure` returns false for any error with no `*GitError` in its chain.
- **Concrete case:** the fetch exits 128 with "connection reset", "early EOF" or HTTP 502, and the following `ls-remote origin HEAD` answers. The result wraps `ErrFetchFailedLocally` and gives `fsck` advice, although the failure was on the transport.
- **What F2 adds to it:** the same flaky fetch on the Bolt pull now yields `BoltSkipFetchFailedLocally` instead of `BoltSkipFetchFailed`.
  - Board writes then no longer return `ErrOwnerOriginUnreachable`.
  - `pairteardown.ReadRunPulled` (`runread.go`) now errors instead of reading the local Bolt.
  - `battencli/cancel.go` refuses instead of taking the end-only path.

**2. LOW: one local-skip detail names no way forward**

- **Changed text:** `internal/fabricengine/bolt.go#pullFetched`, `b.skip(BoltSkipFetchFailedLocally, fetchErr.Error())`.
- **Evidence:** `verbresults.go` says "A non-empty Skipped means no write ran, and SkipDetail names the way forward".
- **Concrete case:** `for-each-ref` fails inside `unreadableTips`, for example on a corrupt `packed-refs`. `fetchFailure` then returns "...; the local refs could not be read: %v", with no command and no next step, and F2 passes that text straight through as the detail.

**Checked, no finding**

- The timeout path of F1 works: `Args` starts with `fetch` and `Timeout` is non-zero.
- The `fetch_failed_locally` skip reaches the `default` branch of every `BoltSkip` switch the fixer listed, including `pullBoltForCatchUp`, where it classes as `CatchUpWaitFailed`.
- The no-upstream check still runs before the new branch, and `ls-remote` runs with no lock held.
- The three new test rows and the added sentinel assertion were each seen to fail with their code broken.

**Note, outside my lens's finding rule:** no test fails if F1's `IsTransportFailure` return or F2's classification in `fetchForPull` or `pullFetched` is removed. Also, `adoptcli`, `runpusher` and the other `boardengine` dependents outside the nine gated packages were not run.

Tool calls: none.
