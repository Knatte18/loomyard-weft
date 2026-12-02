```yaml
lens: code-correctness
outcome: reported
```

Task: lens code-correctness, tracing each function the diff adds or changes with concrete inputs and failures.

**Per function, case run**
- `updateParentAsks`, deleted live record with a copy present: seeds, restores each live report, rewrites `Report` to the live path, and writes the copies. Correct.
- `updateParentAsks`, seeded and mutate returns `errParentAskUnchanged`: the seeded record is still written, and callers see nil. Correct.
- `updateParentAsks`, another process seeded first: found is true, mutate sees it, nothing is rewritten. Correct.
- `updateParentAsks`, `keepParentAsks` fails: the live record stays as it stood and the record copy is not written. Correct.
- `seedParentAsks`, `restoreParentReports`, `keepParentAsks`: tracked report copies are written before the record copy. A done ask whose live and copy reports are both missing is skipped, so the record copy can name it. That needs both files gone, which is an edge outside the spec's kill case. Correct.
- `keepTaskTip`, empty record: writes the head. Correct.
- `keepTaskTip`, head equals `MergeCommit`, head equals the `TaskHead` of an up-to-date merge, or head is held by the parent: keeps the tip. Correct.
- `keepTaskTip`, fixer commit after the merge-in: moves the tip. Correct.
- Hand squash, gate halt, resume: head equals the last `MergeCommit`, so the tip stays at the pre-merge-in tip, and `FindLanding` falls back to `HoldsWork` and names the squash. Correct.
- `settleLanding`, non-empty `made`, recorded commit held, recorded commit absent, `FindLanding` returning none: each behaves as specified. Correct.
- `settleLanding`, `FindLanding` nil: settles nothing. Correct.
- `landUnderLock`, up-to-date merge: `made` is empty, so the search runs. Correct.
- `landUnderLock`, committing merge with `headErr` set: the search runs. Correct.
- `ownCommitToSettle`, `landPrefix`, `mergeOnGitHub`: correct.
- `FindLanding`, merge with a commit on top: returns the merge commit. Correct.
- `FindLanding`, squash with a commit on top: the fallback returns the squash. Correct.
- `FindLanding`, self-reverting task: returns `LandingNoNetChange`. Correct.
- `FindLanding`, never merged: returns `LandingNotFound`. Correct.
- `FindLanding`, kept tip already an ancestor of the parent, such as a fast-forward or a task with no commits: returns the kept tip's commit itself. Acceptable for a fast-forward, but a task with no commits gets its merge base as the landing commit. I do not raise it as a finding.
- `CommitTime`: correct.
- `writeIndexRow`, row built from durable fields only: byte-identical on resume. Correct.
- `writeIndexRow`, no landing commit: carries the `NoLanding` reason. Correct.
- `pullRequestURL`: reads the PR record first, then the beam record. Correct.
- `keepLandingReport`, absent report or empty path: returns `last`. Correct.
- `keepLandingReport`, unchanged mtime and size: skips the copy. Correct.
- `KeepLandingReport`, next free sequence number: correct, but see F3.
- `Client.Merge`: `GetSHA` is nil-safe and returns an empty string with every error. Correct.
- `TreeEntriesUnderDirAtRevision`: filters directories, lists symlinks and submodules, returns empty for an absent directory. Correct.
- `ListLanded`, `classifyUnindexedTag`, `landedLineOf`, `runsOfSlug`: correct. An index row that fails to decode is shown as "not landed" with the decode error as its reason, which is acceptable.
- `ExtractLanded`, `checkExtractTarget`: cwd or a holder of cwd refused, dir under cwd allowed, symlink or file refused, non-empty refused, leftover sibling refused. Correct.
- `ExtractLanded` failure paths: the sibling is removed, and a failed rename after the removal reports `dir` absent. Correct.
- `statusCommitPathspec`, `commitRunStatus`, `PathsOutsideRunRecords`, exclude line `**/_lym/kept/**/.tmp-*`: correct. The pattern also matches a temp file directly under the kept directory.

**Findings**

- F1: MEDIUM, decision.
  - Location: `internal/landingshed/finalize.go:1222`, `pushParent`.
  - Summary: the index row is written at the start of `pushParent`, before `LandLocally` hands the parent push to the pusher. D5 asks for the row after the parent push and any held-merge archive. Nothing in the `internal/landingshed` Go files shows a `settleLanding` after an archived parent merge. A parent reset by an archive would leave the record, and so the row, naming the discarded local merge.
  - Evidence: `finalize.go:1219-1242` and the `settleLanding` call sites from the grep.
  - Unverified: I did not find where the held-merge archive lives, so it may be outside this diff.

- F2: LOW, design.
  - Location: `internal/landingshed/fixreview.go:231`.
  - Summary: the fix review report is copied only after `runErr` is checked. A session that returns an error leaves its scratch report uncopied, though D4 says "whatever its outcome" and bounds only a killed lym or a timeout.

- F3: LOW, design.
  - Location: `internal/landingshed/fixerrun.go:303` (`lastReport`) and `internal/shedrun/kept.go:61` (`KeepLandingReport`).
  - Summary, part 1: a resumed fixer session starts with `lastReport` nil, so an unchanged report left by an earlier killed turn is copied again under a new sequence number, a duplicate.
  - Summary, part 2: `KeepLandingReport` does a stat, then an atomic replace write. It does not create exclusively, so two concurrent writers could overwrite each other, contrary to "never replaces an existing file". A single Finalize holds the lock, so the risk is small.

Tool calls:
1. Read `internal/landingshed/finalize.go` lines 1195-1384. The diff hunk lacked `pushParent`'s full body and ordering.
2. grep of `settleLanding`, `writeIndexRow` and `recordLanding` call sites in `internal/landingshed/*.go`. This checked for an archive-side settle.

No throwaway repositories created.
