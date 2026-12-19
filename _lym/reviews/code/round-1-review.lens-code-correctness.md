```yaml
lens: code-correctness
outcome: reported
```

Task: review the code the diff changes through the code-correctness lens.

**Branches traced, each with the case I ran:**

- **`CopyHub(... Anchor: "backend" ...)`** (cleanup_integration_test.go:75). Case: the `backend` shape. `h.Location` is the prime's location with `AnchorRel` "backend", per hub.go:207. Correct.
- **`pairAnchor(slug)`** (:181-183). Case: the template pair and the beam. It returns `<pair worktree>/backend`, using the prime's `AnchorRel`. This is right as long as each pair of the hub records the same anchor.
  - Template pair: if the anchor were wrong, `lymcwd.Resolve` would return an anchor-gate error, which carries neither `primeName` nor "prime worktree or a beam". The assertions at :190 and :193 would then fail, so the refusal step cannot pass on the wrong error. Correct.
  - Beam: the call must succeed (:199, `Fatalf`), so a wrong anchor fails loudly. Correct.
- **`run(anchor)` / `run(anchor, "--apply")`**, all prime calls from :213 to :435. Case: `anchor` = `h.Location.AnchorPath()` = `<prime>/backend`, which is the only cwd `Resolve` accepts (lymcwd.go:97). Before the change, `h.PrimeWorktree()` equalled this only because the anchor was ".". Each step still asserts specific envelope fields, so a gate refusal would fail every step. Correct.
- **Scratch steps** (:128-150, :336-344). Case: the code reads `WorktreePath()/AnchorRel/.scratch` (segments.go:151), and the test seeds `PrimeWorktree()/backend/.scratch/old-thing`.
  - If the code read the worktree root instead, `scratchSegment` would find no `<root>/.scratch`, return an empty list (scratch.go `ErrNotExist` branch) and leave the child. The check at :336-339 ("--apply left") would then fail, so it can still fail.
  - The link checks run before (:144, `Fatalf` if not a link) and after (:344, same raw target). Correct.
- **Logs seed** (:153-155). Case: the trace file sits in `LogsDirAt(<prime>/backend)`, and the segment sweeps `LogsDirAt(ConfigDirs(location).Anchor)`. Both are anchor-relative, and the dry-run assertion at :227 pins the exact list, so a mismatch fails. Correct.
- **Paths still built from a worktree root** (:350-351 pair branch/commit, :365 `WorktreePath`, :376-377 `wakeWorktree` and its uncommitted file, :430 `primeBranch`). Cases:
  - The git commands resolve from any directory in the worktree.
  - The existence checks look at the worktree root, which is what a teardown removes.
  - The uncommitted file at the root still makes the worktree dirty.
  
  All correct.
- **Removal of `TestCleanupVerb_ScratchSegmentSweepsTheAnchorOfASubpathHub`**. Each of its checks has a counterpart in the kept flow:

  | Deleted check | Kept at |
  |---|---|
  | Link before the run | :144 |
  | Child removed by `--apply` | :336-339 |
  | Link still a link, raw target unchanged | :344 |

  The kept checks are no looser: `Fatalf` on a missing link, `Errorf` on a changed target, the same as before. Correct.
- **Fresh run.** The commit is from 2026-12-19T22:23:30. The package's latest tier2 cost record (22:25:05) and tier1 record (22:26:10) came after it, so the folded flow ran on this tree. I did not open their pass/fail records.

**Findings:** none.

Tool calls:
1. `git log -1` on HEAD and a grep of `internal/hubforge/hub.go` for `AnchorRel` and `PairCodeWorktree`: to get the commit time, which I compared with the cost records' run times, and how hubforge records a hub's anchor for its pairs. My context had neither.

I created no throwaway repositories.
