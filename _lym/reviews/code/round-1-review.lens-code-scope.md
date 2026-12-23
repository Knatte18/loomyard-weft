```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the issue's goal points, and each goal point to the changes that build it (lens code-scope).

**Goal points** (decision record `## Goal`; it has no `Added after Discussion` entries)
- **G1:** the landing advances the beam to the task's merge commit and keeps the parent in its history, also when the trees are equal.
- **G2:** a landing is never reported by an older commit.
- **G3:** the task branch is never deleted before the beam holds its commit.

**Changes and what they trace to**

| Change | Traces to |
|---|---|
| `parentHoldsTaskWorkAt` and `isBeamMergeTask` judge a merge task by ancestry | G1; G3 only for callers of this read |
| `BuildLandingChain` tests ancestry for every `TrueMerge` link | G1 for merge tasks; none for other tasks when `landing.squash` is off (finding 2) |
| `ownLandingCommit` rejects a landing commit the task branch holds | G2 |
| `landsMergeIn` and the `landedDiffEmpty` exception | Forced by G1: otherwise the notice says the beam did not move |
| Slug form moved to `fabriclayout`, with the edits in `darnengine`, `hubgeom`, `beamcli` and its test | Forced: `fabricengine` needs it |
| `doc.go`, `deps.go`, `PATTERN-landing.md` | Forced: they describe the changed rule |
| New cases in the `parentpush` and `landingrecord` tests | Tests of G1 and G2 |
| `headOf` helper and its call sites | Forced by the fixture call cap, per commit 07101b5fa |

**Goal points and what builds them**
- **G1:** built by the ancestry read, the chain change and the empty-diff exception.
- **G2:** built by `ownLandingCommit`, and by the ancestry read that keeps an unlanded merge task off that path.
- **G3:** built only in part. The deletion gate is unchanged (finding 1).

**Findings**

1. **BLOCKING, scope, `internal/fabricengine/destroy.go:675` and `:716`.** The gate that decides whether a task branch may be deleted still accepts an equal tree, so G3 is not built.
   - `checkUnlandedRemoteTip` and `checkUnlandedWork` pass a branch when `mergeChangesNothing(repo, parent, tip)` is true. That is the same tree comparison the diff replaces elsewhere.
   - For a merge task whose merge changes no file and is not in the beam, the origin gate counts unheld commits, then passes on the tree. The branch is deleted, which is the loss the issue reports.
   - The landing fix stops the normal run from reaching teardown too early. Any other removal that reaches the gate unlanded, such as `lym fabric remove` with its origin step, still loses the commit.
   - The change description says "Teardown trusted the same comparison" and that teardown now reads "this one answer". The deletion gate does not.
   - Evidence: `internal/fabricengine/dirtiness.go:54` (`mergeChangesNothing`); `internal/fabriccore/removal.go:349` and `internal/fabriccore/teardownchild.go:246`, the two delete actions with `LandedOn` set to the parent.
   - Fix: make the gate require ancestry for a beam's merge task.

2. **LOW, scope, `internal/fabricengine/landingchain.go:63`.** The ancestry rule covers every `TrueMerge` link, not only merge tasks.
   - `joinQueue` sets `TrueMerge` for any run when `landing.squash` is off (`internal/landingshed/finalize_queue.go:89-94`).
   - A queued ordinary task whose work already reached the parent by a hand squash therefore gets a merge commit with no file change. Before, it was left out as held.
   - The issue asks for this only for merge-in tasks. The change description discloses the effect under `## Design decisions`, but no goal point asks for it.
   - It also differs from `parentHoldsTaskWorkAt`, which still judges such a task by its tree (`internal/fabricengine/replay.go:286`).
   - Fix: limit the ancestry test to merge-task links.

Tool calls: none. No throwaway repository was created.
