```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were carried out as proposed (F2–F5).

**1. MEDIUM — F2, `contracts/orchrole/role-beams.md`, the new "Once the project record exists…" sentence.**
It says the board takes a body edit from the operator or an orch once the record exists. That is false from Finalize on.

- The record still exists there, but `RunHolds` is true, because Finalize is not in `holdFreeProducers`.
- `checkRunLocks` (`internal/boardengine/runlock.go:182-188`) then returns `RunLockedError` for any body change, since `scopeChanged` includes `Body`. It never consults `correctsBody` on that path.
- `internal/boardengine/doc.go` says "From Finalize on the full run lock applies."

A case: an orch follows the role text and runs `lym board upsert` on a project at `running · Finalize`, and is refused. The sentence needs the bound "until Finalize".

**2. LOW — F5, `internal/loomrecipe/pawlrecipe_test.go`, the comment above `TestPawlRecipe_BodyLocksFromRecordWrite`.**
"From Record-Write on … It takes only a wording correction from the operator or an orch" has the same missing bound. From Finalize on, the body takes no edit from anyone, per the same code path. The sentence it replaced ("takes no edit from Record-Write on") was right about those later rows.

No findings on F3 or F4.

I made no further tool calls and created no throwaway repositories.
