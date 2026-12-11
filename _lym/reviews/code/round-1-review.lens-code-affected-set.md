```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads it or describes it, and flag the readers the diff leaves wrong.

**Set per change**

- `checkRunLocks` gains a `correctsBody` parameter.
  - Production callers: `board.go:218` and the two calls in `replay.go`. All three updated.
  - Test seam: `export_test.go:10` (`var CheckRunLocks = checkRunLocks`) needs no change.
  - Test callers: `runlock_test.go:385` and `sketch_test.go:164`. Both updated, passing `false`.
  - Covered.
- New writer gate `isOperatorOrOrchSession(b.strandName)` on the record lock.
  - The existing helper in `taskguard.go:21` is reused, matching `queue.go:128` and `park.go:58`.
  - The web viewer writes with an empty strand name (`boardcli/serveopen.go:111`), so it counts as the operator.
  - Covered.
- `ProjectRecordLockedError.Error()` text changes.
  - Only `runlock_test.go:204` asserts it, and it is updated.
  - Nothing outside `internal/boardengine` matches on this error type or its text (the search found no hits).
  - Covered.
- New `bodyEditRecordWarning` branch for a held beam project.
  - Reported through `UpsertTaskReporting` (`siblings.go:187`), which reaches `boardcli/cli.go:784-790` and `boardserve/write.go:138-139`. Covered.
  - Not reported on the `--record-file` path: `cli.go:779-781` calls `UpsertTaskWithRecord`, which never computes a `RecordWarning`. That path is outside what the diff touches, so I raise no finding.
  - `PromoteTo` and `MergeTasks` do not call it. A beam project is never promoted. Merge reports no record warning before or after the diff.
- `UpsertResult.RecordWarning` doc comment (`siblings.go:157-160`) now says "It names the ways to carry the edit into the record" for both cases.
  - For the new case this is false. The new warning (`decision.go:100-102`) says the edit does not reach the record. It names `lym loom decision add` only for a scope change, not as a way to carry a wording correction into the record.
  - Finding 3.
- Rule "the body takes no edit once the record exists" becomes "only the operator or an orch may correct the body".
  - Updated: `docs/overview.md:987-988`, `boardengine/doc.go`, `runlock.go` (`ProjectRecordHeld` and `ProjectRecordLockedError` doc comments).
  - Left wrong: `contracts/orchrole/role-beams.md:214`. Finding 1.
  - Left wrong: `internal/loomrecipe/pawlrecipe_test.go:131-132`. Finding 2.
  - `contracts/stencils/loom/loom-directive-project-record.md:20` says a member run never edits the record. That still holds.
  - `plugins/ly` skills: no hit.
- PATTERN entries.
  - No declared PATTERN changes are rendered in the directive, so nothing is owed.
  - `PATTERN-refusal-way-forward` binds only the webster, shed and loom packages (`pattern/PATTERN-refusal-way-forward.md:3`), not `boardengine`. The new way forward, `lym board upsert`, is not a denied form.
  - `PATTERN-code-conventions`: `replayCorrectsBody` is a named constant. No issue.
- Commit messages: the single commit 264a65389 has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. None are needed for this lens.

**Findings**

1. **MEDIUM**, consistency, `contracts/orchrole/role-beams.md:214`. The orch role contract still says "The board refuses an edit of the project's body once its project record exists." The diff now lets an orch or the operator correct the body.
   - This is the orch's own instruction, so an orch told to fix a typo will believe the board refuses it and fall back to the decision-record workaround the Goal wants removed. That is the rubric's "Stencil wording" rule.
   - Evidence: `role-beams.md:214` against `runlock.go:191` and `docs/overview.md:988`.
2. **LOW**, consistency, `internal/loomrecipe/pawlrecipe_test.go:131-132`. The doc comment of `TestPawlRecipe_BodyLocksFromRecordWrite` still says "the body takes no edit from Record-Write on". The body now takes the operator's or an orch's edit, so the comment misstates the lock the test pins.
   - Evidence: `pawlrecipe_test.go:132` against `runlock.go:78` (`ProjectRecordHeld` doc).
3. **LOW**, consistency, `internal/boardengine/siblings.go:157-160`. The `RecordWarning` doc ends "It names the ways to carry the edit into the record" and now covers the new case too. The new warning text says the edit does not reach the record and names `lym loom decision add` only for a scope change, so the sentence is false for the new case.
   - Evidence: `siblings.go:159-160` against `decision.go:100-102`.
4. **LOW**, consistency, `internal/boardengine/runlock_test.go:495-497`. The comment `// upsertLocked returns an action upserting patch onto the entry "locked".` now sits on the new `runAgent` constant, and `upsertLocked` at line 237 of the diff has lost its doc comment. The two new helpers were inserted between that comment and its function.
   - Evidence: `runlock_test.go` diff hunk at line 493.

**Tool calls**

- `git grep` for the remaining "takes no edit" / "project record exists" / `ProjectRecordHeld` wording outside the reviewed files, plus `plugins/ly` skills: my context lacked a search of plugins and the remaining callers.
- Read `pattern/PATTERN-refusal-way-forward.md`: its binding scope was not in context.

I created no throwaway repositories.
