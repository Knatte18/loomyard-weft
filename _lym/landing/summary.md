# Report a local catch-up fetch failure instead of blaming origin

Before `lym batten run` resumes a run, it catches up from origin.
That catch-up read a failed run fetch as an unreachable origin.
After a hard crash left the task branch's tip commit as an empty loose object, every pass refused with
"origin is unreachable, so the catch-up acted on no run", although origin answered `git ls-remote` at once.
The refusal now says the fetch failed in the local repository and, where it can, names the corrupt ref.

Closes #316

## What changes

- A failed fetch in `FetchPairTips`, `FetchRecords` or the Bolt pull is now classed.
  Unless it failed on its transport, fabric asks origin with `git ls-remote origin HEAD`.
  If origin answers, the error wraps the new `fabricengine.ErrFetchFailedLocally`.
- That error lists each local branch and remote-tracking ref whose tip commit does not read, with git's own error,
  and points at `git update-ref` and `git fsck`.
  When no such ref is found, it points at `git fsck` alone.
- `gitrepo.Repo.Fetch` wraps the new `gitrepo.ErrFetchTransport` when git's stderr names a failure in transit.
  The stderr itself stays out of the error.
- The Bolt pull skips a local failure as the new `fabriclayout.BoltSkipFetchFailedLocally`, with the error as its detail.
- `lym batten run` refuses such a pass with "the catch-up failed: …" and exit code `PassExitCatchUpRefused`.
  Dobby counts no failing pass on that code and owes the catch-up.
  A first pass that exits with it is a refused start, as for any exit with that code.
- Other users of the Bolt pull change too.
  Callers that read the local board when origin is unreachable now refuse on a local fetch failure and name it.
  Examples are `pairteardown.ReadRunPulled`, and `lym batten cancel` on a run whose task worktree is gone.
  Board owner writes refuse with the local error instead of `ErrOwnerOriginUnreachable`.

## Design decisions

- Origin is probed only after a fetch has failed, so a healthy catch-up pays nothing.
- A transport failure, a timeout or a stall is returned as it is, without the probe.
  A slow link therefore still reads as an origin wait.
- Once origin answers, any other fetch failure counts as local, whether or not a corrupt tip is found.
  The corollary: a transit failure whose stderr matches none of `gitexec`'s transport phrases is classed as local too.
- The Bolt fetch is classed in `fetchForPull`, before the push and board write locks are taken,
  so board writes never wait on the probe.
- The ref scan covers `refs/heads` and `refs/remotes` tip commits only.
  A corrupt tree, blob or ancestor behind an intact tip is not named.
- In the `git fsck`-only case the error carries no git diagnosis of its own,
  only the commands that print it, because `Repo.Fetch` keeps stderr out of its errors.

## To check by hand

- A Bolt pull that fails locally skips as `BoltSkipFetchFailedLocally`, not as an unreachable origin
  (`Bolt.fetchForPull` and `Bolt.pullFetched` in `internal/fabricengine/bolt.go`).
  No test covers this skip.
- A stalled fetch is returned as it is, not classed as local
  (`fetchFailure` in `internal/fabricengine/codetipsettle.go`).
  No test covers that `fetchFailure` returns a transport failure without probing.
- `TestHubCatchUp` in `internal/battencli/catchup_integration_test.go` covers the records fetch failure and
  `ErrFetchFailedLocally`.
  Its new rows empty a code, records or tracking-ref tip, and one fails locally with every tip readable.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
