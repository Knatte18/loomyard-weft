```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals (F2, F3's carried-out part, F4) that the fixer applied.

**F2:** no findings.

**F4:** no findings.

**F3**

**[BLOCKING, narrow reach]** `internal/planparser/targetdirs.go`: the new unparsed-glyph exclusion in `refUnit`. A directory cover no longer reaches an unparsed target under it.

- **Case:** a `language: none` plan. Card 1 edits `src/Core/Casing.cs#Configure`, or `src/Core#Casing`. Card 2 deletes `src/Core`, or renames it.
- **Before:**
  - `RefScope` gave the first target a file scope in `src/Core`, so `RefCovers("src/Core", target)` was true.
  - The second target got a directory scope `src/Core#Casing`, which a cover of `src` reached through the prefix rule.
- **After:** `RefScope(target)` returns not-ok, so `RefCovers` is false.
- **Reachability:** `checkDirectoryTarget` (`validate.go:491`) returns early when the plan has no glyph alphabet, so it does not reject a directory ref in such a plan. I did not check whether another validation check rejects one.
- **Effect:**
  - `conflictsWithEarlier` no longer marks the two cards apart.
  - In the DAG batcher the unparsed edge still orders them, but they can now share a batch.
  - `renameBoundaries` has no unparsed edge, so its batchers lose the boundary altogether.
- **Docs:** `batcher/doc.go` says a card that renames or deletes what an earlier card targets starts a new batch. The `cover == target` branch keeps only the identical-spelling case.

I also checked these, with no finding:
- **Test seeds:** an empty seed makes `importimpact.DeriveSeeds` and `dotnetimpact.DeriveCards` run the whole scope, which is the safe direction.
- **Verify-package check:** `checkVerifyPackageMissing` runs only under the Go toolchain, so the dropped target directories do not reach a `none` plan there.

Tool calls (3, all reads, no throwaway repository):
1. Grep of `gatecli` and `verifypackage.go` for seed use and the check's language gate; neither was in context.
2. Grep for the consumers of `Seed.File` and `Seed.Names`; they were not in context.
3. Read the seed-handling spans of `importimpact/derive.go` and `dotnetimpact/derive.go`; they were not in context.
