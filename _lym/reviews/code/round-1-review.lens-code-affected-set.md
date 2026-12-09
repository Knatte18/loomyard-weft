```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered**

1. **`mergeParent` files the perch-off budget `{max_bounces: 0}` when the merge is clean.**
   - Set: `reviewbudget.Resolve` / `CheckResolved` / `CheckLocal` (an own soft 0 is accepted; a missing own hard cap takes the run-wide one, which is at least 1); `configreg.PrepareRunSettings`, which the test exercises; `internal/reviewbudget/doc.go:5-8` ("a budget of 0 is the off switch").
   - Covered.
2. **`mergeParent` now calls `deps.ParentConflicts`.**
   - Set: `landDeps.ParentConflicts`, with production wiring at `internal/beamcli/deps.go:497` through `ConflictsWith` / `MergeTree`; the `landWorld` fake at `land_test.go:213`; the `land.go:72` comment, which the diff updates; the shared user `pr.go:247`; the `rerunRefusal` wording.
   - Covered.
3. **New result key `code_review`.**
   - Set: `cli.go:305` hands it to `finishVerb` as a generic map. No JSON contract, doc, spec or stencil in `contracts/` or `docs/` names the verb's result keys.
   - Covered; nothing to update.
4. **`mergeParentBody` gains a `reviewed` parameter.**
   - Set: its one caller, `mergeparent.go`; the test at `mergeparent_test.go:279-283`; the rubric stencil `contracts/stencils/loom/loom-rubric-code-review.md:42`, which narrows the range for a merge task and only matters when the perch runs.
   - Covered.
5. **New behaviour claim: "for a beam only behind its parent, the landing fast-forwards the beam branch".**
   - It appears in `doc.go` (added line after the `merge-in` lookup line), the `mergeParent` doc comment, the `cli.go` Long help, the commit message `74a7beac6` and `_lym/landing/summary.md`.
   - Set: the landing code, `internal/landingshed/finalize.go:725` and `internal/fabricengine/landingchain.go:77-83`.
   - **Not covered:** the claim is false against that code (finding 1).
6. **Docs.**
   - Set: the `docs/overview.md` beam entry (updated, accurate on the perch); `contracts/orchrole/role-beams.md:40-42,80-81` (the orch runs `merge-parent` only on a conflict refusal, and a beam only behind its parent skips it, which still holds); `internal/landingshed/doc.go:9-10`, `internal/beamsetting/beamsetting.go:255-259` and `internal/dobbyengine/tasksetting.go:87-88` (they describe the `merge-in` true merge, unchanged and still true).
   - Covered.
7. **PATTERN and rules.**
   - `PATTERN-landing`: the diff adds no verb-side branch move. Kept.
   - `PATTERN-refusal-way-forward`: the new refusal names a re-run through `rerunRefusal`. Kept.
   - `PATTERN-config-key-names`: the summary names `loom.code.max_bounces` in full. Kept.
   - No `PATTERN.md` or `pattern/` text names `merge-parent`, and the directive declares no PATTERN changes, so there is nothing to land.
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are in the range.

**Findings**

1. **BLOCKING, design.** Location: `internal/beamcli/doc.go` (the added line "For a beam only behind its parent, that landing fast-forwards the beam branch."), with the same claim in the `mergeParent` doc comment in `internal/beamcli/mergeparent.go`, the `cli.go` Long help ("for a beam only behind its parent it is a fast-forward"), the commit message of `74a7beac6` and `_lym/landing/summary.md`.
   - Summary: no landing path fast-forwards the beam branch, so the claim is false. The answer key's "a pure fast-forward when the beam is behind" goes unmet, and the docs assert it anyway.
   - Evidence, single landing: `internal/landingshed/finalize.go:725` always passes `NoFastForward: true` to the parent-side merge, and its comment reads "A merge that does not squash never fast-forwards, so it leaves a commit". That reaches `git merge --no-ff --no-commit` through `internal/gitrepo/merge.go:67-68` and `internal/fabriccore/mergeflow.go:263`.
   - Evidence, queue landing: `internal/fabricengine/landingchain.go:77-83` always writes a new commit with `WriteCommitTree`, with the task head as a second parent under `TrueMerge`.
   - Either path leaves a merge commit on the beam branch, never a fast-forward.
2. **NIT, consistency.** Location: `contracts/orchrole/role-beams.md:80-81`.
   - Summary: not wrong. The orch still files `merge-parent` only after a conflict refusal, so in the orch's own flow the new perch-off path is reached only when the operator runs the verb by hand. The diff leaves this coherent; it is noted only as part of the affected set.

**Tool calls**
1. Grep for files naming merge-parent / merge task, then the perch wording in them: the manifest lacked the docs, stencils and specs outside `beamcli`.
2. Grep of the merge-parent, merge-in and perch lines in `role-beams.md`, the rubric stencil, and the `darnengine`, `landingshed`, `beamsetting` and `dobbyengine` docs: to check each member of the set.
3. Read of `cli.go:296-315`, `landingchain.go:60-100` and `role-beams.md:30-85`: the result rendering, the queue landing's commit shape and the orch's rules were not in the manifest.
4. Grep of `contracts`/`docs` for result-key docs, and of `PATTERN.md`/`pattern/` for merge-parent: to check whether `code_review` is documented anywhere and whether a rule names the verb.

I created no throwaway repositories.
