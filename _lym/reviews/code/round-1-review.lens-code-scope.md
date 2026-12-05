```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the Goal point that asks for it.

**Goal points** (the decision record alone is the answer key, with no plan and no `Added after Discussion` entries):

- **G1**: render the role and its autonomy file per worktree from the resolved config.
- **G2**: the four request-mail sections move to on-demand files, each with one pointer line that renders only when its key is on or may be set per task.
- **G3**: the settlement table renders only the worktree level's column, without `lym` and `none` rows, and the whole table moves to an on-demand file.
- **G4**: Chases keep only what the orch does.
- **G5**: Releasing notes keep only what `board-policy` does not say, and point to it.
- **G6**: duplicates go: the cross-hub and cross-machine stamps, the triage settings, and passing a wish to a parent orch.
- **G7**: Escalations from a child state the record-then-resume steps once.
- **G8**: the role renders again at each launch and context cycle, and a hub with every feature on renders the whole role.
- **B1**: nothing an orch must do is lost.
- **B2**: the aim is about half the bytes an orch on a loomyard-like hub reads at start.

**Per change:**

- **C1** `orchengine`: `Paths.Requests`, the `RoleRequest` type and constants, `RoleRequests`, `requestsOf`, `autonomyOf`, and `RenderRoleFile(p Paths)` with condition values. Traces to G1, G2 and G8.
- **C2** `orchcli`: `rolerequests.go` and the `Requests` wiring in `paths.go`. Traces to G2.
- **C3**: the `RenderRoleFile` callers in `start.go`, `resumecontext.go`, `watcher.go` and `start_test.go`. Forced by C1.
- **C4**: the conditional pointers in `orch-role.md`, the four sections removed, the new `role-record-review.md`, `role-code-review.md`, `role-drift-judge.md` and `role-row-reached.md`, and the `orchrole.go` embeds and `OnDemand` entries. Traces to G2.
- **C5** `stopclass`: `RenderActionsAt` and the `rowNames` extraction from `RenderActions`. Traces to G3; the extraction is forced by the two renderers sharing the cell logic.
- **C6**: `AutonomyTableAt`, the new `role-autonomy-levels.md`, the table intro and Whose-value-applies pointer in `role-autonomy.md`, the `markers_test.go` row, the `docs/overview.md` lines and the `doc.go` lines. Traces to G3; the docs and test edits are forced.
- **C7**: the Chases rewrite in `role-autonomy.md`. Traces to G4. Its new dead-driver line matches the role's own `lym batten run <slug>` at `orch-role.md:85`.
- **C8**: the Releasing notes edits in `role-autonomy.md`. Traces to G5; each dropped bullet is covered by `.claude/skills/board-policy/SKILL.md` (Tasks).
- **C9**: the stamp paragraphs removed, the triage settings moved to `role-triage.md`, and the wish-to-parent section moved to `role-beams.md`. Traces to G6.
- **C10**: the Escalations rewrite in `orch-role.md`. Traces to G7, but extends past it (finding 2).
- **C11**: the tests `TestRenderActionsAt`, `TestRenderRoleFile_RendersWhatTheWorktreeHasActive`, `TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest` and the edited `TestRenderRoleFile_WritesEachOnDemandFileBesideTheRoleThatNamesIt`. Forced by C1, C2 and C5.

**Per decision:**

- G1: C1, C2, C3.
- G2: C1, C2, C4.
- G3: C5, C6.
- G4: C7.
- G5: C8.
- G6: C9.
- G7: C10.
- G8: C1 (a nil seam or every request on renders every pointer), C3 (renders on every launch and cycle path).
- B1: C4 and C9 carry the moved text whole. C10 is the exception (finding 2).
- B2: no change reaches it (finding 1).

**Findings:**

1. **MEDIUM, decision**, at `internal/orchcli/rolerequests.go:77-96` and `contracts/orchrole/orch-role.md:40-51`.
   - The Goal's B2 aim of about half the bytes is not met, and the per-worktree request view changes nothing on any hub today.
   - `settablePerTask` is true for all four keys: `TestRoleRequestKeys_NameATaskSettableKeyForEveryRequest` pins it.
   - So every pointer renders on every hub, and loomyard's orch reads the same role text as on a hub with drift on.
   - Sizes went from 44,672 to 36,553 bytes for `orch-role.md` (about 18% less) and from 22,472 to 20,545 bytes for `role-autonomy.md` before rows are dropped. Byte counts are from `wc -c` against `bca1e64bf`.
   - The change description's Sizes section admits the shortfall, but no record entry accepts it.
   - Evidence: decision record Bounds (`_lym/discussion/decision-record.md:42`); `_lym/landing/summary.md` What-changes and Sizes sections.
   - Fix: defer to the run's parent, who accepts the shortfall or files a board note for further cuts. G2's own per-task rule makes the pointers always render, so the diff cannot meet both without a ruling.
2. **MEDIUM, scope**, at `contracts/orchrole/orch-role.md:203-209` ("Every settle below goes the same way").
   - G7 asks to state once the record-then-resume steps that every cause repeats.
   - The new preamble applies "record the call first with `lym loom decision add`, … then run `lym loom resume`" to every bullet below it.
   - That includes cases that never had those steps: a parent lock held too long (a release "never stops a run", so it needs no resume and no decision), an exhausted bounce budget (resume alone grants the budget), and a converged Bouncer accept (no decision before).
   - This adds steps the Goal does not license and contradicts the lock bullet's own text.
   - Evidence: base `orch-role.md` Escalations section (diff 001, lines 59-138).
   - Fix: scope the preamble to the review-escalation causes that carried the steps (arbiter hand-on, `decision`, `stalemate`, loop out of rounds, design call), or say the lock and bounce-budget cases follow their own steps.

I created no throwaway repository. I made no tool calls; everything above came from the inherited context.
