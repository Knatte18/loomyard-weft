---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/gitrepo/trackingwrites.go#updateTrackingRefInProcess
    summary: The opening guard admits the all-zero sha, which UpdateRemoteBranchLeasedUnderHeldLocks's validSHA check lets through; git update-ref given that value deletes the tracking ref, but the in-process path writes forty zeros into the loose ref and logs a move to the null object, so it writes bytes git would not, against PATTERN-gitrepo-client-boundary.
    fix: "In internal/gitrepo/trackingwrites.go, updateTrackingRefInProcess's opening guard, add `|| sha == zeroSHA1` to the conditions that return `false, nil`, so a null new value falls back to the existing `git update-ref -m` call in moveTrackingRef (internal/gitrepo/pushdestination.go), which deletes the ref as git always did. zeroSHA1 is the unexported constant declared in the same file. No other change is needed; the guard's doc comment already says written is false wherever git could write otherwise."
  - id: F2
    carries: F3
    severity: LOW
    class: decision
    location: _lym/landing/summary.md:42
    summary: The Added after Discussion entry orders a count of the code-side git processes of the first Add, but the summary reports 31 for the add with the two pushes and gives the first Add, which makes no push, as 19; whether that substitution meets the entry's measurement order is the parent's call.
    fix: Leave the code and the summary's figures in place and defer this finding to the run's parent, who rules whether the 31-process count of the pushing add, against the reused 37, satisfies the entry's order to count the first Add.
prior:
  - id: F1
    status: resolved
    answer: The guard now requires lowerHex(sha), so an upper-case sha runs git, which writes it lower-cased; the loose and packed old values are held to lower-case hex too. The all-zero sha the same guard still admits is raised as new finding F1.
  - id: F2
    status: resolved
    answer: The sentence that begins `Each such method is pinned in` now stands directly after the read bullets, ahead of the git-dir write bullets, and the methods it covers match cmd/lym/gitrepoboundary_test.go.
  - id: F3
    status: open
    answer: Held by the parent, and no added entry settles it; carried as F2.
  - id: F4
    status: resolved
    answer: appendReflogEntry now reports logged once the whole line is written, and updateTrackingRefInProcess returns the close error instead of falling back to git, so a failed close no longer leads to a second entry.
  - id: F5
    status: resolved
    answer: The opening summary now carries the git-dir write clause, limited to ref and config writes under git's lock file; the fixer's reason holds, since the moved-worktree registration takes no lock, and the clause matches the PATTERN.md index line word for word.
---

### [BLOCKING] The in-process tracking-ref write admits the all-zero sha that git treats as a delete

**Location:** `internal/gitrepo/trackingwrites.go#updateTrackingRefInProcess`

**Issue:** The first focus question asks whether every sha a caller can pass through the guard gets the bytes `git update-ref` would write.
`UpdateRemoteBranchLeasedUnderHeldLocks` in `internal/gitrepo/ownbranch.go` checks its sha only with `validSHA`, whose pattern `^[0-9a-fA-F]{4,64}$` admits upper case, abbreviations, 64-digit names and the all-zero name.
The guard sends upper case, every length but 40 and malformed old values to git, which writes the same bytes as before.
The all-zero name is the exception: it is 40 digits of lower-case hex, so `updateTrackingRefInProcess` writes it.
In a scratch repository, `git push --force-with-lease=refs/heads/main:<tip> <url> 0000…0:refs/heads/main` succeeded and deleted the remote branch.
`git update-ref -m "update by push" refs/remotes/origin/t 0000…0` then deleted the tracking ref.
The in-process path instead writes `0000…0\n` into the loose ref, which git reads as a broken ref, and appends a reflog entry moving the ref to the null object.
`moveTrackingRef` lets that sha through, since it is neither empty nor equal to the current value.
The one production caller, `pushOwnBranchLeased` in `internal/fabricengine/destroy.go`, passes a reset target, so the input is unlikely.
Still, the pattern admits an in-process git-dir write only where git writes the same bytes, and the guard is this round's changed hunk.
A nonexistent object, which `git update-ref` would refuse, never reaches this guard: in the same probe, a push of a sha the repository lacks failed with `bad object`.

### [LOW] The measured add is not the first Add the entry names (carried, held by the parent)

**Location:** `_lym/landing/summary.md:42`

**Issue:** Carried from round 1 unchanged.
The record holds no added entry that settles it, so it stays with the run's parent.

## Notes on the focus questions

- Focus 1 is answered by F1 above.
  The identity, time zone, permission bits and `core.logAllRefUpdates` defaults match git's for every other admitted sha.
- Focus 2: after the line is written, a failed close and a failed rename are both returned as errors, so neither path falls back to git or logs the move twice.
  One narrower case remains: a write that fails part way, as on a full disk, reports `logged` false, so git runs and appends its entry after the fragment, on the same line.
  That leaves one malformed line, not a second entry.
  This round raises new findings only at BLOCKING, so it is noted here and not filed.
- Focus 3: the opening summary, the PATTERN.md index line and the write bullets agree.
  The pinning sentence covers the read bullets above it.
  `cmd/lym/gitrepoboundary_test.go` pins `moveTrackingRef` and `SetBranchUpstream`, which still call `runChecked`.
  It drops `recordPush`, which no longer calls a runner directly, and it does not pin the in-process writers, which call none.
- Outside the changed hunks: `remoteTrackingRefPrefix` in `internal/gitrepo/trackingwrites.go` repeats the value of `remoteTrackingPrefix` in `internal/gitrepo/pull.go`, in the same package.
  `PATTERN-code-conventions` asks for one named constant.
  The constant came in with the first round's diff, and an incremental round files nothing off its changed hunks, so it is noted only.
