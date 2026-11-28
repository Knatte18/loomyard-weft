```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change: the set found, covered or not**

1. **`landing.finalize_lost_races` removed, `landing.batch_max` added.**
   - Covered: `Config`, template, keynames, `RetiredKeys`, config tests, the loomcli fixture, the darn, hardener, jacquard and sampler recipe comments, and `docs/overview.md`.
   - Not covered: `contracts/orchrole/role-landing-halts.md` (F1).
   - `loomrecipe/testdata/…-before-motif.yaml` and `docs/research` are historical.
2. **Gate moved under the lock; lost-race loop removed.**
   - Covered: `landingshed/doc.go`, the `finalize.go` comments, the overview paragraph, and the `PATTERN-gate-slot` site-hold sentence.
   - Not covered: the orch role file (F1).
3. **Batch gate writes no flaky record and no failure record.**
   - Not covered: `PATTERN-gate-slot`, and the `Call` doc comment (F3).
4. **Task worktree detached during the batch gate (new HEAD state).**
   - Covered: `readLocalBranch`, `RefusedPushStands`, `pushClassified`, `parentHoldsTaskWorkAt`, `landingBranches`, `TaskHead`, shed restore, `fabricengine/doc.go`.
   - Not covered: the origin reconcile's target list (F2).
5. **`Shed.Restore`.**
   - Covered: `shedengine/doc.go`, the `ReasonPreconditionUnmet` comment, the loomcli setter and the tests.
   - `loom-status-spec.md`'s precondition prefix still holds.
6. **New `Deps`, `DetachDeps` and `BackstopSeams` seams.** Covered: loomcli's builder, the envkit fill, the battencli and loomcli nil tables, the `//lym:seam` markers and the import allowlist.
7. **`recordLanding`, `landedDiffEmpty`, `recordLandedSize` signatures, and `parentMerger.MoveCodeTo`.** Covered: the callers and the fake.
8. **Backstop in `parentMergeTip` (Parent-Align too) and in `acquireBranchLock`.**
   - Covered: both lock takers I found, `fabriccli/doc.go`, and the `PATTERN-landing` background.
   - I did not file `fabriccli` now importing `landingqueue` under fabric isolation: the rule's list of banned knowledge does not name it, and D6 names that site.
9. **New `.lym` files (`landing-queue/`, `detach-marker`).**
   - Covered: `lymdirs` and the destructive-guard allowlist.
   - Not covered: the cache list in `PATTERN-lym-files` (F4).
10. **New package `internal/landingqueue` and `gitrepo.WriteCommitTree`.**
    - Covered: the pinned run-bound list and the package doc.
    - Not covered: the package tree in `docs/overview.md` (F5).
11. **Declared PATTERN change and glossary line.** `PATTERN.md`, the `pattern/PATTERN-landing.md` rule line and queue section, and the glossary all landed.
12. **Commit trailers.** The range has no `Pattern-Departure:` trailer, so there is none to judge.

**Findings**

**F1. MEDIUM, consistency, `contracts/orchrole/role-landing-halts.md:6-10`**
- The orch's on-demand role file still says Finalize "gates it with no lock held, then takes the parent lock".
- It also says a moved main makes Finalize "merge and gate again, under the lock after a few such races".
- The diff removes both behaviours and never mentions the queue or batch. An orch reading this at a halt is told the wrong flow.
- Evidence: that file, lines 6 and 10, against `internal/landingshed/finalize.go:205-210`.

**F2. MEDIUM, design, `internal/fabricengine/originreconcile.go:469-482` (unchanged; caused by the diff's detach)**
- `originTargets` does `continue` on a worktree entry with no branch or a detached one. That happens before it appends the code target, the records target, or the slug to `pairs`.
- So while a leader's worktree is detached, a run-scope or hub reconcile from another process judges neither of that pair's branches. This includes the pusher's pre-push check, while the records side keeps pushing.
- D5 says "the owner checks resolve the task branch ref". PATTERN-owner-machine has the pusher push only once the reconcile reads the entry as active. The detach marker is not consulted here.
- Not verified: whether entry classification (ended, stopped, owned elsewhere) also comes only from `pairs`, or recovers the slug from batten records. If only from `pairs`, the run's verdict is missing for the whole batch gate and bisection.

**F3. LOW, consistency, `pattern/PATTERN-gate-slot.md:122-130` and `internal/landingshed/finalize.go:255-256`**
- The background says a Finalize gate's passing rerun "is recorded as flaky". It also says Finalize writes the landing failure record when its `landing` call fails.
- The `Call` doc comment says a rerun-passed failure is listed in the landing commit.
- None of this holds for the batch gate: it only logs at Warn and writes no record (`finalize_batch.go:309-314`, `newBatchGate`). A culprit leader writes its record from the prefix gate's result.

**F4. LOW, consistency, `pattern/PATTERN-lym-files.md:20-26`**
- The background lists what under `.lym` is a cache ("Everything else run-related under `.lym` is a cache: …").
- The diff adds two such files, the landing queue (entries and move mark) and the detach marker, and the list names neither.

**F5. LOW, consistency, `docs/overview.md` (package tree, around line 343)**
- The diff adds `internal/landingqueue` but no entry for it in the overview's `internal/` tree. The diff's only overview hunk is the Finalize paragraph.
- Not verified: that the tree is meant to list every package. I saw only that it lists `internal/` packages one per line.

**Tool calls (6)**
1. Grep for old-behaviour wording and `.lym` or lock mentions across docs, contracts and internal: the manifest held no repo-wide doc search.
2. `originreconcilemoves.go` and `prepush.go`, how reconcile moves a branch and what the pre-push check does: neither was in the manifest.
3. `contracts/orchrole/role-landing-halts.md`, `orch-role.md` and the branch mover: surfaced by call 1, not previously read.
4. The rest of the mover, a second doc grep and the `docs/overview.md` landing section: the manifest had only the diff hunk of the overview.
5. `readBranch`, `ffWorktree`, the `PATTERN-gate-slot` lines and flaky mentions: that background file and these functions were not read.
6. `originTargets` and `PairTaskBranch`: one hop past the reconcile, needed to see how a detached pair is judged.
