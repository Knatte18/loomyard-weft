```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions, branches and error paths the diff adds or changes.

**List: function or branch, case run, result**

Clone (`fabriccore/cloneflow.go`, `clonerules.go`, `fabricengine/cloneflow.go`):
- `readArgs`, `cloneArgumentStop`: missing cwd, empty URL, `--discard-work` without `--reset`, single-repo refusals. Order and texts correct.
- `readLayout`: failed layout read gives zero layout and stops. Correct.
- `readHub`, `hubStop`: underivable name, completed, half-built or unreadable hub, reset target refused. Correct.
- **Hub appearing between the hub read and the create:** wrong, see F1.
- `readProbe`, `probeStop`, bootstrap guard, derived-URL binding error: correct.
- `readCode`, `readBoardRecords`, `cloneAfterHubStop` with a seeded clone and an invalid shortname, a join with a failed board read: stop, teardown and cause correct.
- `readAnchor`: marked, invalid recorded anchor, stale marker, subpath naming no directory. Correct.
- `readPrime` failure, a failed action after the create, failed reset or create, failed teardown: correct.
- `runClone` result, error precedence, seed mark and mutations: correct.
- `ResolveShortname`, `ExistingHubRefusal`, `IgnoredPathIsWork`, `SubpathBeforeReset`, `isEarlierLayoutLockFile`: results and printed texts match the base.

Add (`add.go`, `fabriccore/add.go`, `addpreflight.go`, `addadopt.go`, `addparent.go`, `addanchor.go`, `forkrecords.go`):
- Reads and stops: branch read failure, `Hold` error, dirty source, taken target, no remote, no records repository, held branch, detached HEAD, each probe error. Order and error identity correct.
- Probe wait and lock release order on every return: correct.
- `addActions`: adopted, forked, origin branch, anchor move, leftover delete. Correct.
- Failed origin record read: rollback, then regeneration, with the wrapped error. Correct.
- Failure before the code worktree exists: regeneration only. Correct.
- `AddRollback` with a failed inverse action: the rest still run and the first error is returned. Correct.
- Failed fast-forward: the records `worktree prune` the base ran is now skipped. Card 8 licenses this, so no finding.
- Rollback runners using `s.l` where the base used `pairAt` for git in the repository: same repository, no observable difference.
- `resolveAddParent` refusals with entry facts only, then HEAD facts: correct.

Checkout:
- Guards, anchor refusal, mapping back to the engine's errors, failed code switch, records switch or wiring: correct.
- Detached records worktree, failed switch back, failed refresh, regeneration verdict: correct.

Pair branch:
- Each mode, no origin remote, records repository unresolvable, two other-prefix matches, nothing found: correct.

Junctions, scratch link, unwire, exclude and name sets:
- Absent, dangling, drifted or real directory; removal refusals: correct.
- Scratch: failed exclude write, tracked, absent entry with no records worktree, link elsewhere, link with missing target, directory with target present: correct.
- Unwire stat errors and verdict; exclude append and strip; `CheckoutPaths`; `TaskBranchSlugs`: correct.

Hub workspace, IDE builder, test kit:
- Nil builder, nil `Check`, `Check` error, `Build` error, beam with unreadable anchor or settings: correct.
- `removeStaleBeamWorkspaces` now also reads live beam files. This is harmless.
- `BuildWorkspaceFile`, `lymWrittenInPrime`, layout parent rules, `WorktreeSeamRecorder`: correct.

**Findings**

**F1. MEDIUM, class `design`.**
- **Location:** `internal/fabriccore/cloneflow.go` (`CloneRule`, the list holding `ActionHubCreate`) and `internal/fabricengine/cloneflow.go` (`createHub`).
- **Summary:** the clone no longer re-checks that the hub path is free just before creating it, so a hub that appears during the probes now fails with a raw mkdir "file exists" error.
- **What the base did:** after the probe and subpath checks it ran `else if _, err := os.Stat(hubPath); err == nil { return existingHubError(...) }`. This gave "hub already exists at …" with its way forward (whole hub, work origin lacks, or `--reset`).
- **Case:** a two-URL clone without `--reset`. The hub is absent at `readHub`, and another clone creates it while `probeWeftBinding` is on the network. `CloneRule` goes straight to `ActionHubCreate`, and `createExclusiveDir` returns the `Mkdir` error unwrapped. `lastFailed` on `ActionHubCreate` ends the flow and `runClone` returns that error.
- **Also affected:** the one-repository form, between its hub read and the create.
- **Why it matters:** D5 and card 11 require the refusals and errors to stay as before. The existing hub is not damaged, because the create is exclusive.
- **Evidence:** `git diff` of `internal/fabricengine/clone.go` (removed lines just above `createExclusiveDir`, diff piece 015); `internal/fabricengine/destroy.go:1997-2009`; `internal/fabricengine/cloneflow.go` `readHub` and `createHub` (diff piece 017).

**Tool calls:** none; the inherited context held everything this procedure needed.
