```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (fix-proposal lens).

**1. BLOCKING: F2's Bolt change (`internal/fabricengine/bolt.go`, `fetchForPull` and `pullFetched`).** A quick transport failure on the Bolt fetch, followed by an `ls-remote` that answers, now skips as `fetch_failed_locally` with `fsck` advice.

- **Cause:** `gitrepo.Repo.Fetch` turns every non-zero git exit into a plain error with no stderr and no `*gitexec.GitError`. `gitexec.IsTransportFailure` therefore matches only the deadline and stall kills. A connection reset, early EOF, HTTP 502/503/504 or a low-speed-limit stop all pass the new F1 guard.
- **Concrete case:** a Bolt fetch is reset mid-pack, then the small `ls-remote origin HEAD` succeeds.
- **Before the fix:** the pull returned `BoltSkipFetchFailed`, which maps to `ErrOwnerOriginUnreachable`.
- **After the fix:** the new value falls to every reader's `default` branch.
  - `pairteardown.ReadRunPulled` returns an error where it used to read the local Bolt and go on.
  - `battencli/cancel.go` refuses where it used to set `endOnly`.
  - Board writes report a refusal instead of an unreachable origin.
  - `pullBoltForCatchUp` yields `CatchUpWaitFailed` with a notice, and a first pass exits `PassExitCatchUpRefused`, which is a refused start.

The last effect is the harm F1 described, now reachable through the Bolt step.

**2. MEDIUM: F1's wording and the texts resting on it.** The texts state that transport failures are excluded, but only deadline and stall kills are.

- **Affected texts:**
  - the `fetchFailure` doc: "A fetch that failed on its transport … is returned as it is";
  - the `FetchPairTips` and `FetchRecords` docs: "other than on its transport";
  - the `BoltSkipFetchFailed` comment: "failed on its transport, or while the remote did not answer";
  - `_lym/landing/summary.md`: "Any failed fetch but a transport failure is classed as local".
- **Evidence:** `internal/gitexec/doc.go`, "Remote bounds", says `IsTransportFailure` reports "a transfer the low-speed limit stopped". That depends on the stderr of a `*GitError`, which `Repo.Fetch` discards ("Raw stderr stays out of the error", `internal/gitrepo/pull.go`). The F1 premise stays open for any stall that git itself ends with a non-zero exit.

F5 and F6 as proposed: no findings.

Tool calls:
1. Read `internal/gitexec/doc.go` (Remote bounds) and grepped `internal/gitexec/gitexec.go` for the timeout and low-speed handling: my context did not show which remote failures arrive as a `*GitError` with `Timeout` and which as a plain non-zero exit.
