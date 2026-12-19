---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/trackingwrites.go#updateTrackingRefInProcess
    summary: The in-process tracking-ref write accepts an upper-case 40-hex sha and writes it verbatim into the ref and its reflog, where git update-ref writes lower case, so it breaks the same-bytes condition for UpdateRemoteBranchLeasedUnderHeldLocks's caller-supplied sha.
    fix: "In updateTrackingRefInProcess's opening guard in internal/gitrepo/trackingwrites.go, add `|| !lowerHex(sha)` to the conditions that return `false, nil`; `lowerHex` is the unexported helper in internal/gitrepo/refscan_inprocess.go, same package. Git also refuses a sha naming an object the store lacks; every caller passes a sha whose push already landed from this repository, so the object is present, and no existence check is added."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:35
    summary: The new git-dir-write bullets sit between the git-running read bullets and the sentence that pins each such method in cmd/lym/gitrepoboundary_test.go, so that sentence now reads as covering the in-process writers, which call no runner and are not pinned.
    fix: In pattern/PATTERN-gitrepo-client-boundary.md, move the paragraph that begins `Each such method is pinned in` up so it stands directly after the `Fabric parses no git output.` bullet and its continuation line, ahead of the `A write in the git dir runs git` bullet; leave the two new bullets and the gitoracle bullet below it.
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:42
    summary: The Added after Discussion entry orders a count of the code-side git processes of the first Add, but the summary reports 31 for the add with the two pushes and gives the first Add, which makes no push, as 19; whether that substitution meets the entry's measurement order is the parent's call.
    fix: Leave the code and the summary's figures in place and defer this finding to the run's parent, who rules whether the 31-process count of the pushing add, against the reused 37, satisfies the entry's order to count the first Add.
  - id: F4
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/trackingwrites.go#appendReflogEntry
    summary: When the reflog line is written but closing the file fails, appendReflogEntry returns an error, updateTrackingRefInProcess declines, and the git fallback appends a second entry for the same move.
    fix: In appendReflogEntry, return the write error alone as the decline signal and treat a Close error after a full write as written, so the caller goes on to rename the lock and does not fall back to git; or, in updateTrackingRefInProcess, return the close error as an error instead of `false, nil` once the entry may be on disk, so no git fallback runs.
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:3
    summary: The background's opening summary still names only fetch, pull and push under the remote-refs lock, and lacks the clause the PATTERN.md index line gained on in-process git-dir writes.
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md line 3, insert before the final clause `fetch, pull and push run under the remote-refs lock.` the clause `a git-dir write runs in process only where git writes the same bytes, under git's lock file;`."
---

### [LOW] Upper-case sha written verbatim by the in-process ref write

**Location:** `internal/gitrepo/trackingwrites.go#updateTrackingRefInProcess`

**Issue:** The guard checks only `validSHA` (`internal/gitrepo/gitrepo.go:36`, which admits upper-case hex) and a length of 40, then writes `sha + "\n"` and the reflog entry as given.
`git update-ref` writes the object name in lower case, which the correctness fork confirmed in a throwaway repository.
The push paths resolve the sha locally and always pass lower case.
`UpdateRemoteBranchLeasedUnderHeldLocks` (`internal/gitrepo/ownbranch.go:240,253`) passes its caller's sha through after only `validSHA`, so its write can depart from git's bytes, against the condition the pattern entry states.

### [LOW] Pinning sentence now follows the write bullets

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:35`

**Issue:** The sentence "Each such method is pinned in `cmd/lym/gitrepoboundary_test.go`, like every other CLI-bound method." referred to the git-running reads above it.
The diff puts the in-process write bullets between them.
The in-process writers call no runner and are not in `gitrepoPinnedRunBoundMethods`, so the sentence now misstates them.

### [LOW] Measured add differs from the one the entry names

**Location:** `_lym/landing/summary.md:42`

**Issue:** The record's added entry says to "count the code-side git processes of the first Add".
The summary reports 31 for the add that pushes twice, and 19 for the first Add, which makes no push.
The pushing add is the one the board entry's 37 describes, so the substitution has a reason, but the entry's order is the parent's to read.

### [NIT] A failed close can double the reflog entry

**Location:** `internal/gitrepo/trackingwrites.go#appendReflogEntry`

**Issue:** `errors.Join(writeErr, file.Close())` reports a close failure after the line reached the file.
The caller then removes its lock and returns `false, nil`, and `moveTrackingRef` runs `git update-ref`, which appends its own entry for the same move.

### [NIT] Background summary lags the index line

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:3`

**Issue:** `PATTERN.md`'s entry now ends "a git-dir write in process only where git writes the same bytes, under git's lock file", and the background's opening summary has no such clause.

## Focus verdicts

- `update-ref -m` against the in-process ref write: lock name, exclusive create, reflog before rename, `0666`/`0777` modes under the umask, reflog creation under `core.logAllRefUpdates`, appending to an existing reflog when logging is off, and the old value taken from the loose ref or `packed-refs` all match git. An unchanged value never reaches the write, since `moveTrackingRef` returns first. No `reference-transaction` hook is lost, since lym's hooks directory holds only fabric's post-checkout hook. A non-files ref backend declines through `readsInProcess`. The one byte difference is F1.
- `refWriteSettingsInProcess` and `identityPart`: precedence (environment, then `committer.*`, then `user.*`, then `EMAIL`), last-wins across scopes, the trimmed set, and the decline on `GIT_COMMITTER_DATE` agree with git. `RepositoryConfig` follows includes and handles `GIT_CONFIG*` and `GIT_COMMON_DIR`. Wrapped and `--git-dir` handles decline. No defect found.
- `setUpstreamInProcess` and `mayHoldBranchSection`: the bytes match two `git config` calls for a file with or without a trailing newline, the permission bits are copied, and a held lock, an existing or possibly escaped section, a symlinked config or a quoted word declines. The seed caller in `internal/fabricengine/destroy.go:1929` gets the same path. A failed write leaves the file unchanged and removes only its own lock. No defect found.
- Lock ownership: both writers remove the lock only while they own it. A rename failure after the reflog entry leaves the state git leaves. The git fallback after a decline runs as before. The one leftover is F4.
- PATTERN entry, background and `doc.go`: they agree with the code and with the added entry's wording. The gaps are F2 and F5.
- Tests: `TestPush`'s first-push step checks the config section bytes, the reflog line's shape and that no lock is left. `TestPush_AFailedRecordAfterALandedTransferStillSucceeds` checks the held-lock decline. No test checks the other decline conditions, `packed-refs` or logging turned off, as the summary's hand-check list says. Both tests are tier 1, and the directive's unrun list is `none`.
- `recordPush` dropped from the pinned list: its body now calls only `moveTrackingRef` and `SetBranchUpstream`, both still pinned, so the drop follows from the change and loses no check.
- Claims: the summary says the before figure was reused and not measured again. It gives a path sign: neither `update-ref -m "update by push"` nor a `config branch.*` call ran. 37 − 31 = 6 matches three processes saved per push over two pushes. The census preamble and the README index entry agree with the change. The scope question is F3.

## Rejected

- Duplicate file-name constants (`localConfigFileName`, `packedRefsFileName` beside `dotgit`'s): these names are fixed by git's on-disk format and cannot go stale, and `dotgit`'s are unexported in another package, so `PATTERN-code-conventions`' named-constants rule is not broken.
- `.lock` files outside `lock` (`PATTERN-lym-files`): that rule places lym's own locks. A git-dir lock file is git's protocol, and the widened `PATTERN-gitrepo-client-boundary` requires it.
- A second `packed-refs` parser beside `dotgit`'s `parsePackedRefs`: `PATTERN-sole-parsers` lists no git format, and the new reader declines on shapes the other accepts, so they are not interchangeable.
