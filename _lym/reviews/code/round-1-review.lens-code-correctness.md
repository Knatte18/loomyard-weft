```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function, branch and error path the diff adds or changes, I ran one concrete case through the code and checked the result.

**Cases run**

- **`pattern.TreeDirs`**
  - anchor `""` with root `/w`: `Rel` fails, so it returns `["."]`. Correct.
  - anchor equal to root: `rel == "."`, so it returns `["."]`. Correct.
  - anchor `/w/sub`: returns `["sub", "."]`. Correct.
  - anchor `/elsewhere`, a standalone state dir: `../..` is not local, so it returns `["."]`. Correct.
  - root `""` with anchor `""`: `Rel` gives `"."`, so it returns `["."]`. Correct.
- **`pattern.InTree`**
  - dir `"."` matches `PATTERN.md` and `pattern/x`.
  - dir `"sub"` matches `sub/PATTERN.md` and `sub/pattern/x`, but not `other/PATTERN.md` and not `subpattern/x`.
  - Correct.
- **`pattern.ReadOverview` and `readOverviewIn`**
  - Both overviews present: the anchor's is returned.
  - Anchor missing: the root's is returned.
  - A directory named `PATTERN.md` at the anchor is skipped and the root's is read.
  - A stat error other than not-existing at the anchor is returned at once, without falling back.
  - Neither present: `nil, nil`.
  - An empty file at the anchor gives a present, non-nil empty slice and wins.
  - All correct.
- **`pattern.Directive`**
  - Empty `worktreeRoot`: `"", nil` with no stat.
  - Empty anchor: reads the root only.
  - A whitespace-only file at the anchor makes PATTERN inactive even when the root holds one, as the summary documents.
  - Correct.
- **`patternlint.readOverview`, working-tree side:** a `ReadOverview` error is wrapped as `patternlint: pattern: stat …`. An absent overview gives `nil`, and `bytes.ReplaceAll(nil)` stays `nil`. Correct.
- **`patternlint.readOverview`, revision side**
  - `ls-tree rev -- sub/PATTERN.md` runs with cwd at the worktree root, so the pathspec is root-relative.
  - An empty listing moves on to `"."`.
  - `show rev:sub/PATTERN.md` uses a tree-root path.
  - An `ls-tree` or `show` error names `treePath`.
  - Correct.
- **`patternlint.Lint`, `BaseAt` and `mergedBytes`:** the anchor is threaded through every `readOverview` call, and `latestParentMerge` is unchanged. A base whose overview is at the root and a head whose overview is at the anchor measure across the move. Correct.
- **`loomshed.patternPlanFindings`**
  - `PatternBase` nil returns early.
  - With no overview, `ReadOverview` gives `nil, nil`, so it returns `nil, nil`.
  - A read error is returned.
  - A directory in the overview's place is now treated as absent. Before, `os.ReadFile` returned an EISDIR error; the new behaviour matches `Directive`.
  - Correct.
- **`loomshed.PatternBaseReader`:** a `mergeBase` error is wrapped, an empty answer goes to `BaseAt`'s "no revision" error, and the anchor is passed on. Correct.
- **`PlanContext.AnchorPath` constructions:** both production builders set it (`loomcli/validate.go:352`, `shedrecipe/entries_gate.go:180`). Correct.
- **`loomshed.NewVerifyGate` headroom lint:** passes `anchorPath`. In the guards gate, `mergeBase` is nil, so the lint is skipped. Correct.
- **`gatecli.runKeyLints` and `runLints`**
  - With a nil location, the anchor equals `request.root`.
  - In a hub, `request.root` joined with `AnchorRel` is the anchor.
  - `request.root` is set to the gate's root before the call (`run.go:103`).
  - Correct.
- **`landingshed.judgeParentMerge`**
  - With an empty `tip`, it reads the parent tips and `tip` is reassigned. The result is the same as the old `newTip`.
  - Every early return gives `tip`.
  - `TreeDirs(AnchorPath, WorktreeRoot)` with an empty `AnchorPath` gives `["."]`, the old behaviour.
  - Correct.
- **`landingshed.computeOverlap`:** with dirs `["sub", "."]`, `sub/PATTERN.md` counts as overlap and `other/PATTERN.md` does not. Correct.
- **`loomcli.raddleBoardContext`:** a `ReadOverview` error becomes `read PATTERN.md: …`, and an absent overview gives an empty overview. Correct.
- **`hardenshed.SandboxRoot` callers:** both production callers pass `AnchorPath()` (`hardencli/cli.go:137`, `loomcli/hardenwiring.go:220`). Correct.
- **`pairteardown.clearWorktreeSandbox`**
  - `NamedWorktree(hub, slug).WorktreePath()` equals the old `fabricengine.WorktreePath(prime, slug)`, which is `HubPath/slug`.
  - With no recorded anchor, the anchor is `"."` and the behaviour is the same as before.
  - With anchor `sub`, the clear verb runs at `<wt>/sub`, which the strict cwd gate accepts.
  - A `NamedWorktree` error is returned to the caller.
  - Correct.
- **`fabriccli.isOwnSandboxRoot`**
  - Root resolved into `<wt>.weft/sub/.lym/harden-sandbox`: the walk passes `<wt>.weft/sub` (not a worktree root) and then `<wt>.weft`, which maps to `<wt>`. `ResolveWorktree` matches, and the anchor's sandbox root resolves to the same path, so the dir is admitted.
  - A real `<wt>/.lym/harden-sandbox` in a worktree anchored at `sub` gives a mismatch, so it is refused.
  - `<wt>/sub/.lym/harden-sandbox` with anchor `"."` gives a mismatch, so it is refused.
  - At the filesystem root, `Dir(dir) == dir` ends the walk with false.
  - Correct, and the refusals fail closed.
- **`fabriccli.inOwnSandboxRoot`:** the first match on the `.lym/harden-sandbox` name, walking up, is the same position the old container-equality check found. Correct.
- **Callers that pass `PaneCwd` (webster, weaver, `shuttlecli`, verify fixers):** hubgeom sets `PaneCwd` to `l.AnchorPath()` (`hubgeom.go:127`, `webstergeom.go:33`, `weavergeom.go:26`). Standalone sets `PaneCwd` and `WorktreeRoot` both to the target. Correct.
- **burler:** `Directive(geom.WorktreeRoot, geom.RepoRoot)`. Hub mode passes the anchor and the worktree path (`hubgeom.go:230-232`). Standalone passes the target for both. Correct.

**Findings**

None. Every case above gave the right result, and no error was swallowed or misreported. I created no throwaway repositories.

**Tool calls**

1. Searched for the `PlanContext{` constructions and the `SandboxRoot(` callers, and read `fabricengine.WorktreePath` and `Location.WorktreePath`. My context did not show whether every plan-context builder sets `AnchorPath`, whether every sandbox-root caller passes the anchor, or whether `NamedWorktree`'s path equals the old path.
2. Read how gatecli sets `request.root` before `runKeyLints` (`run.go:85-110`), to confirm that root is the worktree root the anchor's relative path joins onto. My context lacked it.
