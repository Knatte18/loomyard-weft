```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Task restated: check the F1/F2 change set for siblings, docs or twins left stale.

Searches rerun, each over all `.go` and `.md` files outside `_lym` and `.lym`:
- **F2's "name of no entry" wording:** no leftover in the `runNeed` and `Cleanup` comments, `internal/fabriccli/doc.go`, the `fabric.go` help or `pattern/PATTERN-fabric-boundary.md`. The other hits are unrelated "holds no entry of" phrases.
- **F1's origin-only sweep texts:** every place that describes the origin-only sweep now carries the review-author rule where it lists the skipped cases. That covers the `Cleanup` comment, `doc.go`, the `fabric.go` Long, both pattern files and the `CleanupEntries` comment. `internal/fabricengine/topology.go:20`, `internal/fabriclayout/verbresults.go:55` and `internal/fabriccli/cleanup.go:95` need no change.
- **`pattern/PATTERN-pair-remote.md:94`:** "no verb archives or deletes a branch on origin for it" still holds now that the sweep skips the review author's branch, so it needs no edit.
- **Code twins:** `ReviewAuthor` is set in `readOriginOnly` and re-read in `readUnderLock`'s origin-tip block through the same helper (`setAsideTagReviewed`). `RunHere` and `RunStands` branches skip the read, and a `RunHere` branch is already skipped as an entry.
- **Help-text cap:** the guard gate passed, so the `fabric.go` Long stays within its 2000-byte cap.

No throwaway repositories created.

Tool calls:
1. `grep` for the "no entry" phrasings, to check F2's set of texts, which my context lacked.
2. `grep` for the origin-only phrasings, to check F1's set of texts.
3. `grep` for "no verb archives or deletes", to check the pattern line against the new rule.
4. `sed` on `internal/fabriclayout/verbresults.go` lines 40–75, to read the entry field docs my context lacked.
5. `sed` on `internal/fabriccli/cleanup.go` lines 85–110, to read how skipped entries are counted.
6. `grep` for `RunHere` in non-test Go, to find other readers of the skip case.
