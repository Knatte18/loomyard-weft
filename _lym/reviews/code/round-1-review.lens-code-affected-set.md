```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the affected set I found, and whether it is covered:**
- **`RenderRoleFile(path)` becomes `RenderRoleFile(Paths)`.** Callers are `orchcli/start.go:877`, `orchengine/resumecontext.go:32`, `orchengine/watcher.go:211`, and the tests in `start_test.go:1639` and `prompt_test.go:87,129,187`. All of them are updated, and every production caller passes the full `Paths`. Covered.
- **New on-demand files** (`role-autonomy-levels.md`, `role-code-review.md`, `role-drift-judge.md`, `role-record-review.md`, `role-row-reached.md`). `orchrole.OnDemand` is updated. Readers are `roleFilesChangedSince` (`prompt.go:189`), `contracts/stencils/registry_test.go:29` (which iterates the map) and `markers_test.go:40`, which gains a levels row. Covered.
- **Role sections moved out** (record review, code review, drift judge, row reached, triage settings, parent-orch wish, stamps). No Go string, doc, stencil or spec outside `contracts/orchrole` cites the old section headings. The request producers (`loomcli/rownotice.go:108`, `driftengine/judgeparent.go:35`) name no role section. Covered.
- **`role-autonomy.md` now holds one column without `lym` and `none` rows.** `docs/overview.md:2243-2245` is updated. `docs/overview.md:2223` ("seats every call at full") still holds. `internal/beamcli/cli.go:58,225` still holds. `docs/research/orch-unattended-rules.md` is a dated study and is not required to follow. `pattern/PATTERN-autonomy-table.md:22` is **not covered** (F5). The cross-references inside `role-autonomy.md` to rows the column now drops are **not covered** (F3).
- **New `AutonomyTableAt` and `RenderActionsAt`.** `orchengine/doc.go` and `stopclass/doc.go` are updated. Covered.
- **New config readers in `orchcli/rolerequests.go`.** Judged against `PATTERN-config-key-names` and `PATTERN-code-conventions`: **not covered** (F1, F2).
- **Escalation prose consolidated in `orch-role.md`.** Judged under "Stencil wording": **not covered** (F4).
- **Commit messages.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. No departure to judge.
- **Declared PATTERN changes.** My directive declares none, so nothing to raise.

**Findings:**

- **F1 — BLOCKING, consistency.** Location: `internal/orchcli/rolerequests.go:66`. The `logger.Debug` message names a config key as separate `"module"` and `"key"` attributes instead of the full `<module>.<dotted path>` that `configengine.KeyName` renders. This breaks `PATTERN-config-key-names`. Evidence: `rolerequests.go:66`. The established form is at `internal/hubgeom/beammodes.go:229`, which logs `"key", configengine.KeyName(...)`.

- **F2 — BLOCKING, consistency.** Location: `internal/orchcli/rolerequests.go:18-20,30-33`. The file declares the module names `"loom"` and `"drift"` and the key paths `"code.review_ask_parent"`, `"discussion.review_ask_parent"`, `"judge_ask_parent"` and `"notify_parent_on"` again as new literals. Each already exists as a constant elsewhere:
  - `internal/loomengine/config.go:786` (`loomModule`)
  - `internal/driftengine/config.go:33` (`configModule`) and `:117` (`keyJudgeAskParent`)
  - `internal/loomcli/parentseatwiring.go:32-35`
  - `internal/loomcli/rownotice.go:20` (`notifyParentOnKey`)

  This breaks `PATTERN-code-conventions` "Named constants": one constant, declared once and referenced everywhere. The fix exports the owning engine's constants and references them.

- **F3 — MEDIUM, design.** Location: `contracts/orchrole/role-autonomy.md:132`. "Where the knock-off row has lym post a stall, never relay a halt you find no settling action for" points to the knock-off row, which the column now always drops: `none` at halts, `lym` at full (`internal/stopclass/actions.go:277-279`). The new intro (`role-autonomy.md:13-14`) says only that lym takes every left-out step "or nobody does". So an orch at halts cannot tell that no lym post comes, and may leave a halt open that nobody ever posts. Stencil wording rule: the base table let the orch resolve this rule, and the change weakens it. The fix states the knock-off behaviour per level in the prose.

- **F4 — MEDIUM, design.** Location: `contracts/orchrole/orch-role.md`, the new "Every settle below goes the same way" paragraph (diff 001 lines 59-65). "Record the call first with `lym loom decision add` … then run `lym loom resume`" now governs every bullet below it. In the base text that step belonged only to the decision, stalemate and out-of-rounds causes. It now also reaches the parent-lock release, which records nothing and never stops a run, plus the exhausted bounce budget and the converged Bouncer accept, which had no decision step. The Goal asked only to state the repeated record-then-resume steps once, so this adds a rule it did not ask for. The fix scopes the paragraph to the causes that carry it.

- **F5 — LOW, consistency.** Location: `pattern/PATTERN-autonomy-table.md:22`. The background still says `orchengine.AutonomyTable` "fills the role file's marker". `role-autonomy.md` is now filled by `AutonomyTableAt`'s column, and only `role-autonomy-levels.md` gets `AutonomyTable`. The rule document is left stale. Evidence: `prompt.go` `RenderRoleFile` (diff 006 lines 328-331).

**Tool calls:**
1. Grep of `docs/`, `pattern/`, `PATTERN.md` and `internal` for mentions of `role-autonomy.md` and `AutonomyTable`, and for "same for every orch" wording. The manifest had not covered docs or other packages that describe these.
2. Grep for references to the moved role sections and for readers of `orchrole.OnDemand`. Needed for the callers and tests outside the manifest.
3. Grep of the request-mail producers for role-section references, plus a read of `contracts/stencils/registry_test.go:25-45`, which iterates `OnDemand` and was not in the manifest.

I created no throwaway repositories.
