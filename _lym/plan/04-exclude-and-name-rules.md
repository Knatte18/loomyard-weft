# Card 4 — exclude-and-name-rules

**Create:**
- `plan:internal/fabriccore#ExcludePattern` -> `func ExcludePattern(anchorRel, name string) string`
- `plan:internal/fabriccore#WithExcludeLines` -> `func WithExcludeLines(content string, lines []string) string`
- `plan:internal/fabriccore#WithoutExcludeLines` -> `func WithoutExcludeLines(content string, strip map[string]bool) string`
- `plan:internal/fabriccore#ExcludeLinesToStrip` -> `func ExcludeLinesToStrip(anchorRel string, names []string, sameAnchor map[string]bool) map[string]bool`
- `plan:internal/fabriccore#WarpExcludeLines` -> `func WarpExcludeLines(anchorRel string, paths []string) []string`
- `plan:internal/fabriccore#AnchoredDirExclude` -> `func AnchoredDirExclude(anchorRel, dirName string) (relDir, entry string)`
- `plan:internal/fabriccore#DedupUnion` -> `func DedupUnion(groups ...[]string) []string`
- `plan:internal/fabriccore#FilterHubReserved` -> `func FilterHubReserved(names []string) []string`
- `plan:internal/fabriccore#PathspecNames` -> `func PathspecNames(dirs []string) []string`
- `plan:internal/fabriccore#JunctionNames` -> `func JunctionNames(dirs []string) []string`
- `plan:internal/fabriccore_test#TestExcludeLines` -> `func TestExcludeLines(t *testing.T)`
- `plan:internal/fabriccore_test#TestJunctionNameSets` -> `func TestJunctionNameSets(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#pathspecNames`
- `internal/fabricengine#junctionNames`
- `internal/fabricengine#ExcludeAnchoredDir`
- `internal/fabricengine#seedWarpExcludeLines`
- `internal/fabricengine#seedGitExclude`
- `internal/fabricengine#unseedGitExclude`
- `internal/fabricengine#seedScratchLinkExclude`
- `internal/fabricengine#unseedScratchExclude`
- `internal/fabricengine#ExcludePatternForTest`
- `internal/fabricengine#wiredNamesFromConfig`
- `internal/fabricengine/doc.go`

**Delete:**
- `internal/fabricengine#excludePatternFor`
- `internal/fabricengine#stripExcludeLines`
- `internal/fabricengine#excludeLinesToStrip`
- `internal/fabricengine#dedupUnion`
- `internal/fabricengine#filterHubReserved`
- `internal/fabricengine#TestExcludePatternFor_AnchorsToRepoRoot`
- `internal/fabricengine/unwire_exclude_test.go`
- `internal/fabricengine#TestFilterHubReserved`
- `internal/fabricengine#TestDeployedLymPathspec_YieldsNoDuplicateLym`
- `internal/fabricengine_test#TestSeedGitExclude_AnchorsPattern`

**Uses:**
- `internal/fabricengine#mutateGitExclude`
- `internal/fabricengine#namesWiredInSiblingWorktrees`
- `internal/fabricengine#scratchLinkedInSibling`

**Intent:** Move the rules of `gitexclude.go`, `warpexclude.go` and `junctionnames.go` into `internal/fabriccore` as pure functions, which the engine's exclude writers and name-set loaders call (D2, D6).
Every exclude file's bytes and every name set stay as today (D5).

`mutateGitExclude` stays the one mutator, under its lock and atomic replace; each caller's rewrite closure becomes a call of a core rule:

- `ExcludePattern` is today's `excludePatternFor`: `/` plus the slash form of `anchorRel` joined with `name`, no trailing slash.
  Its callers, `seedGitExclude`, `seedScratchLinkExclude`, `unseedScratchExclude` and the export `ExcludePatternForTest`, call it (`grep -n excludePatternFor internal/fabricengine/*.go` finds them and `doc.go`'s mention at `:679`, which names `fabriccore.ExcludePattern`).
- `WithExcludeLines` appends each line the content lacks, trimmed comparison, adding a newline to content that does not end in one, keeping order and never removing a line; `seedGitExclude`, `seedScratchLinkExclude`, `seedWarpExcludeLines` and `ExcludeAnchoredDir` use it, so an unchanged result writes nothing as today.
- `WithoutExcludeLines` is today's `stripExcludeLines`; `unseedGitExclude` and `unseedScratchExclude` use it.
  `unseedScratchExclude` keeps asking `scratchLinkedInSibling` only when a line would go.
- `ExcludeLinesToStrip` is today's `excludeLinesToStrip` over the census map `namesWiredInSiblingWorktrees` reads, which stays the engine's.
- `WarpExcludeLines` returns `/<anchorRel>/<path>` per listed path, `/<path>` at anchor `.`.
- `AnchoredDirExclude` returns the `check-ignore` path `ExcludeAnchoredDir` asks git about and the `/<rel>/` entry it writes.

The name sets move too: `DedupUnion` and `FilterHubReserved` are today's `dedupUnion` and `filterHubReserved`; `PathspecNames` is the structural committed set unioned with the filtered config dirs; `JunctionNames` adds the structural never-committed set between them.
`pathspecNames` and `junctionNames` keep their config loads and call them, and `wiredNamesFromConfig` in `structuraldirs_test.go` calls `fabriccore.JunctionNames`.

**Tests.**
`TestExcludeLines` (tier0, parallel) has rows for the pattern at `.`, at a subpath and with an OS separator; append to empty, to content lacking a trailing newline and with the line present; strip keeping order and spacing; a strip set keeping a name a sibling links at the same anchor; the warp lines at `.` and a subpath; and the anchored-dir entry at both.
`TestJunctionNameSets` (tier0, parallel) has rows for a config naming neither structural directory, one repeating `_lym`, which appears once, a hub-reserved name filtered, and `.lym` in the wired set and never in the pathspec set.
They add about 0.05 seconds to a tier0 run.

Deleted, with what holds each:
`TestExcludePatternFor_AnchorsToRepoRoot` and `TestSeedGitExclude_AnchorsPattern` (the anchoring rule, at tier0 and at tier1): the pattern rows.
`TestExcludeLinesToStrip`, the only test of `unwire_exclude_test.go`, which goes with it: the strip-set rows.
`TestFilterHubReserved` and `TestDeployedLymPathspec_YieldsNoDuplicateLym`: the name-set rows.
Kept, each alone guarding a rule: `TestMutateGitExclude_ConcurrentMutationsPreserveExistingContent` (the lock under concurrent writers), `TestExcludeAnchoredDir_AnchorsToSubpath` (a `check-ignore` exit 1 mapped to a write of the entry), `TestExcludeAnchoredDir_AlreadyIgnoredWritesNothing` (the `check-ignore` read that writes nothing), `TestSeedWarpExclude_SeedsWarpOnlyOnce` (the warp side alone is written), `TestJunctionNames_NoFallbackOnLoadFailure` (the load failure), `TestConfigDirs` and `TestStructuralNameSets_ForAConfigNamingNeitherStructuralDirectory` (its `.lym` slug refusal).

`internal/fabriccore/doc.go` gains: the rules of the exclude lines fabric writes and strips, and of the wired and pathspec name sets.

**ImpactSummary:** five engine helpers become core rules called from the exclude writers and name loaders in the same files; the exclude file's bytes are unchanged, and five tests that pinned the same rules at tier0 and tier1 give way to two core tables.

**Commit:** 4: fabric: move the exclude-line and name-set rules into fabriccore
