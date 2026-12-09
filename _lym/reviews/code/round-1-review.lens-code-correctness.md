```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function, branch and error path the diff adds or changes on concrete inputs.

**What I ran**

- **`mergeParent`, `ParentConflicts` fails** (fake `parentConflictsErr = "the fetch failed"`): correct. `rerunRefusal` returns `lym beam merge-parent: read whether the beam conflicts with its parent: the fetch failed; way forward: … run \`lym beam merge-parent b\` again`. Nothing is filed and nothing is left half-done.
- **`mergeParent`, `conflicts == false`, hub caps `{3, 5}`**: correct. The budget is `{code.max_bounces: 0}`, `CodeReviewCaps` is never called, and there is no hard key. `reviewbudget.Resolve` takes the soft cap from the task's own 0 and the hard cap from the run-wide one, since the task's own hard cap is 0. The run-wide hard cap is at least 1, so `CheckResolved` (hard ≥ soft) passes, and a soft cap of 0 turns the perch off (`reviewbudget/doc.go:5,8`).
- **`mergeParent`, `conflicts == false`, `CodeReviewCaps` would fail**: correct. The call is skipped, so a clean merge files even when the hub's budget cannot be read.
- **`mergeParent`, `conflicts == true`, caps `{0, 0}`**: correct. `rounds = max(0, 1) = 1`, hard `= max(0, 2) = 2`, the same as before the change.
- **`mergeParent`, `conflicts == true`, caps `{3, 5}`**: correct. Soft 3, hard `max(5, 4) = 5`.
- **`mergeParent`, `conflicts == true`, `CodeReviewCaps` fails**: correct. The error is wrapped and returned, as before.
- **`mergeParent`, beam already up to date** (parent tip is an ancestor of the beam's head): correct. `MergeTree` is clean, so a perch-off task is filed, as the answer key asks.
- **`mergeParent`, no parent tip at all** (both local and upstream empty): `beamParentTips` returns `present = []`, so `ParentConflicts` reports false and a perch-off task is filed. Nothing would conflict, so this is acceptable.
- **`ParentConflicts` against the time the task actually merges**: wrong. See finding 1.
- **`mergeParentBody(reviewed=false)`**: correct. The body ends after the "already up to date" bullet with one trailing newline.
- **`mergeParentBody(reviewed=true)`**: correct. The text is byte-identical to the old body.
- **Result map `code_review`**: correct. It equals `conflicts`.
- **The claim, in the changed doc comments, that a beam only behind its parent gets a fast-forward landing**: wrong. See finding 2.

**Findings**

1. **MEDIUM, design.** `internal/beamcli/mergeparent.go:63-79`. Whether the perch runs is decided once, when the task is filed, from the beam's head and the parent's tips at that moment. The task's merge-in actually runs later, when the dobby starts it "at any time", and again at Finalize ("Finalize merges the parent in again at landing"). By then the parent branch, or a member landing into the beam, can have made the merge conflict. That task's darn writer then settles the conflicts with the perch off, so they get no review of their own, which the answer key keeps for a conflicting merge. Evidence:
   - `internal/beamcli/deps.go:197-225`: `beamParentTips` reads the beam's HEAD and the parent's tips at call time.
   - `internal/beamcli/cli.go`: the Long help says the dobby starts the task at any time and that Finalize merges the parent in again.
   - `internal/beamcli/mergeparent.go:91-102`: the budget is frozen into `run_settings`.

2. **MEDIUM, design.** `internal/beamcli/mergeparent.go:75`, `internal/beamcli/doc.go:194` and `internal/beamcli/cli.go:19-20` (new lines). They claim that for a beam only behind its parent, the landing fast-forwards the beam branch. The landing code makes a merge commit instead, on both paths:
   - `internal/landingshed/finalize.go:725` merges with `NoFastForward: true`. Its comment reads: "A merge that does not squash never fast-forwards".
   - `internal/gitrepo/merge.go:67-68` runs `git merge --no-ff`.
   - The queued landing at `internal/fabricengine/landingchain.go:77-81` writes a new commit whose parents are the old beam head and the task head when `TrueMerge` is set. `finalize_queue.go:54` sets `TrueMerge` for `merge-in`.

   So the beam gets a merge commit, not a fast-forward. The comments are false, and the answer key's "a pure fast-forward when the beam is behind" is not delivered. Whether that gap is a scope finding is the handler's or the scope lens's call.

**Tool calls**

- `grep`/`sed` for `beamParentTips` (twice: the first search missed its definition), the `landingchain.go` true-merge loop and the head of `mergeParent`. The context lacked how the tips and HEAD are read, the queued-landing commit shape, and where the conflict read sits in `mergeParent`.
- `sed` of `internal/beamcli/deps.go:190-235`, for the body of `beamParentTips`.

I created no throwaway repositories.
