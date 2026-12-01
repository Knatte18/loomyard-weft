```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change, find everything that reads or describes it, and report what the diff leaves wrong.

**Per change, the set found and whether it is covered**

1. **Three new gitrepo methods** (`FirstParentSHAs`, `FirstParentPathCommits`, `FirstParentMessagesContaining`):
   - Boundary pin list `cmd/lym/gitrepoboundary_test.go:64-66`: covered.
   - `internal/gitrepo/doc.go`: covered by the paragraph the diff adds at :22-23. Line 10 ("Reads of local objects and refs go through go-git … and spawn no git") still states the absolute form, but the list of CLI-bound reasons that follows qualifies it, as it already did for blame.
   - `pattern/PATTERN-gitrepo-client-boundary.md` bullet: added, but see finding 1.
   - `PATTERN.md:24` one-liner and the pattern's `Rule:` line 7 ("in `internal/gitrepo`, local reads via `readGoGit` and `dotgit`"): not updated. See finding 1.
   - `docs/overview.md:399` ("go-git for local reads"): a one-line summary, already loose before the diff. Not a finding.
2. **`CommittedAnchoredFileHistory` deleted:**
   - Callers: none left in Go.
   - Test subtest: removed.
   - The test file header: updated.
   - `docs/research/hub-services-cpu-profile.md:62` still names it. That file is a measurement report, so it is exempt from going stale. Covered.
3. **`recordsFirstParentCommits` renamed to `recordsFirstParentLine`:** no remaining references. Covered.
4. **`TrailerCommits` reimplemented:**
   - Callers: `driftwiring.go:332`, `decision.go:1852`, `projectrecord.go:104` and `FindTrailerCommit`.
   - None changes its signature or contract. Covered, apart from the config-driven output change the code-correctness lens owns.
5. **`AnchoredFileFirstParentHistory` reimplemented:**
   - Callers: `loomcli/wiring.go:924`, `weavercli/wiring.go:60` and `projectrecord.go:108`.
   - Signature unchanged.
   - `committedfile.go`'s file header is updated. Covered.
6. **`recordHistoryFrom` signature changed:** its only caller (`recordHistory`) and its test (`recordhistory_test.go`) are both updated. Covered.
7. **Commit messages:** there are no `Pattern-Departure:` trailers and nothing needs one. Covered.
8. **Declared PATTERN changes:** the directive declares none. Nothing to check.

**Findings**

1. **MEDIUM, consistency.** `pattern/PATTERN-gitrepo-client-boundary.md:13-16`, the new bullet.
   - It says "A local read runs git **only** where go-git lacks the mode … or where its walk grows with the history."
   - Several pinned local reads run git for neither reason:
     - `IsAncestor` and `CommitsNotIn`, because "object existence does not show reachability" (`internal/gitrepo/ancestry.go:2-3`).
     - `NewPathsIn` (`gitrepo.go:170`), `ConflictedFiles` (`merge.go:151`) and `MergeHeadPresent` (`merge.go:233`).
   - The section's `Rule:` line (`pattern/PATTERN-gitrepo-client-boundary.md:7`) and `PATTERN.md:24` still say local reads go via `readGoGit` and `dotgit`. The rule text and its new exception therefore disagree with each other and with the pinned list in `cmd/lym/gitrepoboundary_test.go:24-67`.
   - Fix: drop "only", or phrase the bullet as reasons among others ("a local read also runs git where …"). Optionally fold the exception into the `Rule:` line.
2. **LOW, consistency.** `_lym/landing/summary.md`, `## Merge danger`.
   - The blast radius says `loom`, but the switched `AnchoredFileFirstParentHistory` also feeds the weaver state history in `internal/weavercli/wiring.go:60`. The summary's own "What changes" section names that caller too.
   - Fix: a one-word radius that covers both loom and weaver, such as `fabric`.

**Tool calls**
- One grep for leftover `CommittedAnchoredFileHistory`, `recordsFirstParentCommits` and `readWhole` references, and for the other places that state the go-git local-read rule. My context had only the earlier `-l` file list, which mixed in `PathRevisions` hits, and had not searched docs or PATTERN.md for the rule wording.
