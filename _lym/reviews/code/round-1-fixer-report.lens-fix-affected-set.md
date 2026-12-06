```yaml
lens: fix-affected-set
outcome: reported
```

Fixes cover most sites, but three still describe the old route and two more may be intentional.

**Task:** rerun the search for sites that route a closed-scope call to "a board note for a new task", and check the fix covers every member, not only the sites the review named (F2, F3, F6, F7).

Reviewed with two searches. F1, F4, F5, F8–F16 have no set premise, so I did not check them.

**MEDIUM: `contracts/orchrole/role-run-calls.md:139`**
- Text: "A scope correction on a run whose decision record exists goes through `lym loom decision add`. Once the task's scope is closed, it is a board note for a new task instead."
- This is the same closed-scope route as F6's `role-landing-halts.md`, in the same `contracts/orchrole` directory.
- The same file already says elsewhere that closed-scope calls become rulings, at lines 15 and 52 ("filing only work the run does not do as a board note in the task's project").
- Line 139 contradicts the changed lines 15 and 52.
- The fix to F6 (and F7) left it as it was.

**LOW: `docs/overview.md:1322`**
- Text: "Once the task's scope is closed, the parent files the answer as a board note saying so instead."
- This is a closed-scope call on a stop answer (`decision add` versus a board note).
- F7 updated `docs/overview.md:1458` and `1476` but not this twin.

**LOW: `internal/shedadapters/bouncer.go:204`**
- Text (comment on `ScopeClosed`): "…and filing every other call as a board note."
- It describes the escalation routes that F2 changed.
- The same file's lines 1916–1948 now say rulings plus a board note only for outside work.
- The comment is stale.

**Possibly intentional, not counted as findings:**
- `contracts/stencils/sampler/sampler-template-agent.md:40` routes a scope-changing operator decision to "a board note for a new task". The review did not name it.
- `contracts/stencils/darn/darn-template-write.md:92`, `contracts/stencils/loom/loom-rubric-code-review.md:150` and `contracts/orchrole/orch-role.md:249` file a record correction as a note. That is the F12 decision, which belongs to the parent.
- The plan-amendment texts keep the board-note route: `role-run-calls.md:145`, `internal/websterengine/recordbatch.go:132`, `internal/loomcli/wiring.go:1660` and `internal/shedadapters/webster.go:38`. They concern amendments, not rulings, and `decision rule` sets no scope or plan.
- `internal/boardengine/recordupsert.go:114` names a board note for a change to a landed record, which is not a run call.

**Calls made (2 of 6):**
1. A repo-wide grep for the old route phrases, excluding tests and `_lym`/`.lym`. My context held only the earlier narrower grep, which missed the other phrasings.
2. Reading `role-run-calls.md:135-140`, `docs/overview.md:1319-1323`, `bouncer.go:202-205` and `sampler-template-agent.md:37-41`. My context did not show these lines.

No throwaway repositories created.
