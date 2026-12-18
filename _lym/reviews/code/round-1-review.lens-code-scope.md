```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Per change**

- **C1** (`internal/boardengine/arrasrelease.go:29-41`): builds the new `route` value. A task with no `MotifReason` that carries the bug or enhancement label now gets two routes: a darn upsert, and a motif upsert carrying `motif_reason` with a pointer to `lym board entry-types`. Every other task keeps the bare motif upsert. This traces to goal points G1 and G2.
- **C2** (`internal/boardengine/arrasrelease.go:15-18`): the doc comment on `checkArrasReleases`. C1 forces it, because the old comment no longer matches what the refusal names.
- **C3** (`internal/boardengine/doc.go:352`): the package doc's line on the Draft refusal. C1 forces it, because the package doc states what the refusal names.
- **C4** (`internal/boardengine/arrasrelease_test.go:14-19`, `24-54`, `67-69`, `89-97`): test rows for a bug task with no reason (own recipe and board default) and for a bug task with a reason, plus `wantRoutes`. C1 forces it, because the old shared assertion on the bare motif upsert no longer holds for a bug task with no reason.
- **C5** (`internal/boardengine/arrasrelease_test.go:98-103`): follows the named motif route, then releases. C1 forces it, because it pins that the route C1 names passes the board's checks. It is test coverage of C1, not new scope.

**Per decision** (the record has a `## Goal` and no `Added after Discussion` entries)

- **G1**: the way forward names `motif_reason` when the task's type needs one. Built by C1, at `arrasrelease.go:31-36`, under the same condition as `lacksMotifReason` (`motifreason.go:53`).
- **G2**: the way forward names darn as the route for a bug or light enhancement, as `lym board entry-types` gives it. Built by C1, at `arrasrelease.go:32,35` (darn first, plus the `lym board entry-types` pointer).
  - The entry's "Idea" offers G1 or G2. The diff names both, which stays inside what the entry offers and matches the motif rule's own refusal (`motifreason.go:43`).
  - Darn is offered for any enhancement, not only a light one. That matches the motif rule's predicate, so it is not a scope widening.
- The board entry's problem statement: a task that already carries a reason, or carries neither label, keeps the bare motif upsert. Built by C1 at `arrasrelease.go:29-30`, and pinned by C4's row `ArrasBugTaskWithAMotifReasonIsRefused`.

**Findings**

None. Every change traces to a goal point or is forced by one, and every goal point is built.

No tool calls made. No throwaway repositories created.
