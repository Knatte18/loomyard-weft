```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries. Its goal points come from `## Goal`, `## Idea`:
- **G1.** When `plan.Ahead.Creates(oldRef)` holds, `renameDeclSource` derives the new declaration from the snapshot plan's own Create declaration, not from quarry.
- **G2.** `planparser.AheadScope` carries the snapshot plans' declarations.
- **G3.** Failing that, `contracts/specs/loom-plan-checks-spec.md` and `contracts/stencils/loom/loom-fragment-plan-ahead.md` state the gap: a card renames such a symbol only after the dependency merges.

**Per change:**
- **C1.** `internal/planparser/ahead.go` adds the `Declarations` field, fills it in `AheadCreates` and adds `AheadScope.Declaration`. Traces to G2.
- **C2.** `internal/planglyph/handle.go` extracts `renameOldSymbol` and adds the branch that uses the ahead declaration (`handle.go:151-155`). `renameDeclSource` now calls it. Traces to G1.
  - The code keys on `Ahead.Declaration(oldRef)` rather than `Ahead.Creates(oldRef)`. Every key in `Declarations` is a Create handle, and `parseCreateField` also appends that handle to the group's `Refs` (`parse.go:782`), so `Creates` holds too. The two conditions agree wherever a declaration exists.
- **C3.** The new `rename-old-unresolved` detail at `handle.go:164-167` covers a member the scope creates with no declaration head. Traces to G3, the residual case where derivation fails.
- **C4.** The spec bullet at `loom-plan-checks-spec.md:138-141` and the stencil lines at `loom-fragment-plan-ahead.md:18-19` trace to G3. They state the remaining gap: a member created without a Create declaration.
- **C5.** The `internal/planglyph/doc.go` and `internal/planparser/doc.go` lines are forced by C1 and C2, whose package docs would otherwise go stale.
- **C6.** The `allowedStatusConsumers` entries in `internal/planglyph/status_enforcement_test.go` are forced by C2, which moved the status read into `renameOldSymbol`.
- **C7.** The rewrite of `renameDeclSource`'s doc comment, the Found-only paragraph moving to `renameOldSymbol`, and the comment line-break commits are forced by C2's extraction.
- **C8.** The tests `TestCanonicalizeHandles_RenameOldAheadCreated` and the `TestAheadCreates` additions are forced by C1–C3.

**Per decision:**
- G1 is built by C2 and C3.
- G2 is built by C1.
- G3 is built by C3 and C4. The diff does both the derivation and the residual-gap statement. G3's "failing that" licenses stating the gap for the case the derivation cannot cover, so the statement adds no scope.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built.

Tool calls: none. No throwaway repositories were created.
