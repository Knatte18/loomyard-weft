# Name the corrupt ref when a catch-up fetch fails while origin answers

Before `lym batten run` resumes a run, it catches up from origin.
Until now that catch-up read every failed run fetch as an unreachable origin.
After a hard crash left the task branch's tip commit as an empty loose object, every pass refused with "origin is unreachable, so the catch-up acted on no run",
even though origin answered `git ls-remote` at once.
`gitrepo.Repo.Fetch` drops git's stderr, so nothing on the batten side could tell a local cause from a network one.

## What changes

- `internal/fabricengine/codetipsettle.go`: when the fetch in `FetchPairTips` or `FetchRecords` fails, fabric asks origin once more with `git ls-remote origin HEAD`.
  If origin answers, the error wraps the new `ErrFetchFailedLocally`.
  It also lists each local branch and remote-tracking ref whose tip commit does not read under `git cat-file commit`, with git's own error.
  Its way forward is the `git update-ref` that moves such a ref to an intact commit, plus `git fsck`.
  If no tip is unreadable, the error points at `git fsck` alone.
  If origin does not answer, the fetch error is returned unchanged.
- `internal/battencli/catchup.go`: `fetchRunForCatchUp` returns an `ErrFetchFailedLocally` error unchanged, as it already does for `ErrRecordsLayout`, instead of wrapping it in `dobbyengine.ErrOriginUnreachable`.
  The pass then refuses with "the catch-up failed: …" and exit code `PassExitCatchUpRefused`, which carries the git error and the ref.
  Dobby treats that code like the origin-wait code: it counts no failing pass and keeps the catch-up owed.

## Design decisions

- The probe runs only after a fetch has already failed, so a healthy catch-up pays nothing.
  `Fabric.withTransportCause` uses the same "ask origin after a failed fetch" step for the warp pull.
- Any failed fetch is classed as local once origin answers, whether or not a corrupt tip is found.
  So a fetch that failed for another local reason no longer claims origin is unreachable either.
- The scan covers `refs/heads` and `refs/remotes` and reads each distinct tip once.
  Git's fetch negotiation reads both sets, so a corrupt object behind either can make the fetch fail.

## Test

`TestHubCatchUp/A_task_branch_tip_whose_object_is_empty_returns_an_error_naming_the_branch_not_ErrOriginUnreachable` builds a hub with a pair, commits on the pair's branch and empties that commit's loose object file.
It asserts the catch-up error does not wrap `ErrOriginUnreachable` and names `refs/heads/<branch>`.
On the code before this change it fails: the error reads "origin is unreachable" and wraps the bare fetch failure.

## Merge danger

**Door:** two-way
**Blast radius:** batten
