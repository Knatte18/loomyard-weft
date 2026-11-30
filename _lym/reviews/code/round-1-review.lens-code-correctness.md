```yaml
lens: code-correctness
outcome: reported
```

The code-correctness lens is done: I traced each function and branch the diff adds or changes. Two findings, both in how `fetchFailure` classifies a failed fetch, and one LOW note on what the extra probe costs.

**Functions and branches, the case run, and the verdict:**
- **`fetchFailure`, probe fails** (origin refuses, auth fails, remote missing): `fetchErr` is returned unchanged, and the caller still wraps it as `ErrOriginUnreachable`. Correct.
- **`fetchFailure`, probe answers on an empty origin:** in a throwaway repo, `ls-remote <empty bare> HEAD` exits 0 with no output, so it counts as answering. Correct.
- **`fetchFailure`, probe answers and the tip object is empty:** in a throwaway repo, `git fetch` fails with "object file … is empty / fatal: bad object refs/heads/master", and `for-each-ref` still lists that ref and exits 0. `cat-file commit <sha>` exits 128 with "bad file", so the ref is listed with git's error. Correct.
- **`fetchFailure`, probe answers but the fetch failed on a timeout or stall:** classed as a local failure. Wrong, see F1.
- **`fetchFailure`, probe answers but the remote-refs lock could not be taken:** classed as a local failure with `fsck` advice. Misleading, see F2.
- **`fetchFailure`, `for-each-ref` fails:** returns `ErrFetchFailedLocally`, the fetch error and the read error. Correct.
- **`fetchFailure`, nothing unreadable:** the error points at `fsck`. Correct.
- **`unreadableTips`:** a line with no space is skipped, a repeated sha is read once (memoised), and a symbolic `refs/remotes/origin/HEAD` resolves to its target's sha, so it is deduplicated. The pair worktree is linked to the prime, so the scan covers every branch in the hub repo. Correct.
- **`FetchPairTips` and `FetchRecords`:** the records-layout check still runs first, and each wrap keeps the `%w` chain. Correct.
- **`fetchRunForCatchUp`:** an `ErrFetchFailedLocally` error is returned as is. The refusal then takes the default branch of `catchUpFailure` ("the catch-up failed: …"), and `passExitCode` gives `PassExitCatchUpRefused`. Correct for real corruption.
- **`hubRunVerdict` fetch in `arm.go`:** the error is only logged at debug and the verdict is kept. Correct.
- **Dobby's own catch-up:** `catchUpWaitReason` now gives `CatchUpWaitFailed` instead of origin, and the retry backoff is unchanged. Correct.

**Findings:**

- **F1 — MEDIUM, design.** `internal/fabricengine/codetipsettle.go:66-79` (`fetchFailure`): a fetch that times out or stalls is reported as a local failure, with `fsck` advice, whenever the follow-up `ls-remote` answers.
  - Evidence: `gitrepo.Fetch` returns the `*gitexec.GitError` from `run` through `withRemoteRefs` (`internal/gitrepo/pull.go:59-61,84-85`; `internal/gitrepo/gitrepo.go:75-77`). That error carries a non-zero `Timeout` on a deadline or a stall (`internal/gitexec/gitexec.go:122-125,263,349`), which is a transport failure (`internal/gitexec/transport.go:114-123`).
  - `fetchFailure` looks only at the probe and never checks `gitexec.IsTransportFailure(fetchErr)`. On a flaky link, a small `ls-remote` can succeed right after a large fetch stalled, so the fetch is wrapped in `ErrFetchFailedLocally` and the pass exits `PassExitCatchUpRefused` instead of `PassExitOriginWait`.
  - That matters most on a first pass: `firstPassExited` owes a catch-up only for `PassExitOriginWait`, so this exit becomes a refused start (`internal/dobbyengine/starts.go:410-422`).
  - Fix: check `gitexec.IsTransportFailure(fetchErr)` first and return `fetchErr` unchanged when it holds.

- **F2 — LOW, design.** `internal/fabricengine/codetipsettle.go:66-75`: a fetch that failed because the remote-refs lock could not be taken is also classed as a local failure and told to run `fsck`.
  - Evidence: `HoldRemoteRefs` returns a lock error before git runs (`internal/gitrepo/remoterefslock.go:29-39`), and `withRemoteRefs` passes it on (`:48-52`). The probe then answers, the tips all read, and the error points at `git fsck`, which does not apply. The lock error text is still included.
  - Fix: run the corrupt-tip scan and give `fsck` advice only for a git exit (`*gitexec.GitError`) that is not a transport failure. Return any other failure unchanged.

- **F3 — LOW, design.** `internal/fabricengine/codetipsettle.go:67`: when origin is down and silent, the probe roughly doubles the wait.
  - Evidence: `ls-remote` is a remote subcommand (`internal/gitexec/transport.go:21`), bounded by `remoteDeadline` (10 min) and `stallBound` (30 s, two tries) (`internal/gitexec/gitexec.go:42,47,227`). A fetch that already stalled twice is followed by a probe that stalls twice again, adding about 60 s or more per fetch on each catch-up try.
  - Fix: skip the probe when `fetchErr` is a timeout (the F1 fix does this), or bound the probe with `gitexec.RunWithin` and a short deadline.

**Tool calls:**
1. Throwaway repo under the scratchpad: real git behaviour of `fetch`, `for-each-ref`, `cat-file` and `ls-remote` on an empty loose tip object and an empty origin. The context had no record of git's actual behaviour.
2. `gitrepo.run`, `withRemoteRefs` and the `Timeout` lines in `gitexec`: whether a fetch timeout reaches `fetchErr` as a `GitError`. The context lacked `run` and the lock wrapper.
3. The remote deadlines and `HoldRemoteRefs`: the probe's cost and the lock-failure path, which the context lacked.
