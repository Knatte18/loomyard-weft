```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set agrees with its surroundings and covers each finding's full set.

Sets left unchecked: none.

**MEDIUM: the long help promises a skipped entry that the code does not always give** (`internal/fabriccli/fabric.go`, `--remote` paragraph; also `doc.go`, the `Cleanup` comment and the `PATTERN-fabric-boundary` bullet).
- The help says "one whose run still stands at its board entry is listed as skipped".
- `runNeed` returns `stands=true` when origin's ledger holds the slug and the local board lacks it. It also does so when the name ends in a standing run's slug. `CleanupEntries` then lists nothing, so a run standing on origin's board can be silently left out.
- The help names neither omission.
- `doc.go` and the `Cleanup` comment say only "one whose need cannot be told from the local board", which does not describe the suffix case, such as `bob-adopted-weft`.
- In the `PATTERN` bullet, "A branch whose run stands at its entry in origin's run ledger is listed as skipped and kept" is unqualified and contradicts the two omission sentences before it.

**LOW: comments stale after the under-lock re-read.**
- `fabriccore/cleanup.go`, `CleanupOrphanFacts.ArchiveError`, still says "the failure to read the tip or the branch's origin record". `readUnderLock` now also stores a failed re-read of origin's runs there.
- `fabricengine/cleanup.go`, the `Cleanup` doc, still says "An orphan a worktree turned live since the enumeration gets no entry". An origin-only branch that a run came to need under the lock now gets none either.

No other sibling caller, test or doc disagrees in what these searches showed. `CleanupBranchEntry.Skipped`, `archive_tag` and `remote_pending` have no other consumer that needed the change.

Tool calls:
- Grep for `cleanup --remote`, `origin_only` and `fabric cleanup` across the repo: my context had no repo-wide list of texts describing the verb.
- Grep for consumers of `CleanupBranchEntry` and `Skipped`: my context did not show who reads the entry.
- Grep for `archive_tag` and `remote_pending`: my context did not show other consumers of F5's fields.
- Grep for ledger readers, `OriginOnlyBranches` and cleanup mentions in `PATTERN`: my context did not show the sibling readers.

No throwaway repository was created.
