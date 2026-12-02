```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the set searches for F1 and F2 and found one stale leftover.

**Findings**

1. **LOW**, `internal/fabricengine/pull.go:213`, `(*Fabric).warpUpstreamSHA`.
   - **Issue:** The method has no caller left. Its only call site, `s.f.warpUpstreamSHA()` in the pull reads, was replaced by `(*pullSteps).warpUpstreamSHA(reader)` at `pull.go:571`. The diff `99d3dfdd5..f55837c68~1` shows that replacement.
   - **Evidence:** A grep for `warpUpstreamSHA` finds only the definition at `pull.go:213`, the reader method at `pull.go:580` and its call at `pull.go:571`. This is stale code the change set left behind, not part of the review's findings.

**Per finding**

- **F1 (bolt pull upstream):** no other site is affected.
  - Of the diff's removed upstream reads, only `bolt.go` changed to a reader read that swallows a pruned tracking ref and returns no error.
  - Every other converted caller goes through `reader.upstream` and treats `hasUpstream == false` as an error where the old code did.
    I checked `pull.go:581` and `parenttips.go:382`. Both still return an error for a pruned ref, with different wording. The change description already says some messages change.
  - The remaining `UpstreamSHA()` callers (`pushclassified.go`, `pull.go:867`, `snapshotpushowed.go:72`, `destroy.go`) were not converted. They keep the old behaviour.
- **F2 (run reader's exported reads):** the run reader (`internal/pairteardown/runread.go:205-230`) calls `HeadContains`, `OriginParentHoldsTaskWork` and `ParentHoldsTaskWork`, and the fix converts all three.
  - `HeadContains` and `parentHoldsTaskWorkAt` now build a reader.
  - `OriginParentHoldsTaskWork` goes through `parentHoldsTaskWorkAt`, so it is covered.
  - `OriginCodeTip` is already in `snapshotorigin.go`.
  - One handle still opened by hand sits inside this set, at `warpforward.go`'s `repo.HeadContains` and `repo.CommitContains`. It is the reader's own `repo(worktreePath)` handle, so that is fine.
  - `CommitExistsAt`, `IsAncestorAt`, `PathRevisions` and `FileAtRevision` open `gitrepo.New` directly. The run reader does not call them, and they read no HEAD or ref by name, so they are outside F2's premise.

**Tool calls (4 of 6)**
1. Grepped `.upstream(` and `UpstreamSHA()` callers, read `runread.go:205-230`, and grepped `gitrepo.New` and `pair.code.` in the three files. My context lacked the caller sets and the run reader's calls.
2. Ran `git diff 99d3dfdd5 f55837c68~1` filtered to removed upstream reads. My context lacked the base-side readers.
3. Read `pull.go:205-232` and `575-592`, and `parenttips.go:376-392`. My context lacked the `warpUpstreamSHA` bodies, and the converted caller in `parenttips.go`.
4. Grepped `upstreamSHAAt` and `warpUpstreamSHA` callers. My context lacked the dead-code check.

No throwaway repositories created.
