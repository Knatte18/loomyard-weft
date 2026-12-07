```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced every change in the diff to a Goal point of the decision record, and checked each Goal point for the change that builds it.

**Goal points** (decision record alone; the record has no `Added after Discussion` entries)
- G-D11: builds D11 whole. That covers the answerer-start row, the `beam.answerer` and `beam.answerer_timeout_min` worktree keys read through dobbyengine, the start through shuttle in a pane with a stencil under `contracts/stencils/autonomy`, the verdict file, deadline and settle, the relay and the hand-on through D4, and the launch's shell guard. The guard is a Spec field, a shellguard switch and rows, applied by claudeengine and codexengine, with deny rules for any write outside the verdict file.
- G-D12: the drain at off; a verdict is relayed only when answerer-start still gives `lym` at the level read when the verdict settles; the table test and the stopclass test.
- G-D5: D5 without its release re-read clause. It removes the three role files, their embeds, their marker rows, the level line and AutonomyTableAt's use; RenderRoleFile deletes stale copies; orch-role.md gains the AUTONOMY rule and the level-free rules; the pointers are rewritten; role-triage.md's full-stamped rules move into the triage agent's stencil.
- G-D13: D13 whole, both PATTERN changes, and the overview's Autonomy prose.
- D14, merging the two parts, sits in the record's Decisions section and is no `Added after Discussion` entry. The diff builds both parts' work.

**Per change**
- `stopclass` answerer-start row and its `TestDecide_ActionRows` row → G-D11, G-D12.
- `stopclass.RenderActionsAt` and `TestRenderActionsAt` removed, `stopclass/doc.go` → forced by G-D5 (no caller is left once AutonomyTableAt goes).
- `orchengine/autonomytable.go` deleted, `AutonomyTable` moved into the test file, `cmd/lym` test-only allowlist entry for `RenderActions` → forced by G-D5 (RenderRoleFile was its only production caller).
- `orchengine` seam import allowlist trimmed (8f71ae190) → forced by G-D5.
- `agentconfig` RoleAnswerer and template skills, `agentname.RoleAnswerer` → G-D11.
- `beamsetting` keys, `dobbyengine` config, template and test → G-D11.
- `landingshed` unnamed beam keys → forced by the new worktree keys (G-D11).
- `beamcli/dobbyautonomy.go` and `dobbydeps.go` wiring → G-D11.
- `autonomyengine` answerer.go, mailbox, relay, paths, module, the item HandOn field, the forward's hand-on note, doc.go → G-D11 and G-D12.
- `autonomyengine` item_test.go table, answerer_test.go, module_test refactor → G-D12 table test, and G-D11/G-D12 behaviour.
- Stencils `autonomy-answerer`, `autonomy-hand-on` and `autonomy-reply-answerer`, their registry entries and `roleOpeningStencils` → G-D11.
- `autonomy-kind-chase`, `-notice`, `-run-notice`, `-run-post` and `-triage` edits → G-D5 (level-bound rules move into the module's stencils, the Go and stencil seats the Goal takes).
- `shuttleengine.Spec.ReadOnly`, `shellguard/readonly.go`, the Rows wiring, and the `notWordFrom` bracketBody change with its Root-Cause fix 694173d97 → G-D11; the helper fix is forced by the dashed allow-list words.
- claudeengine readonly.go, settings, manifest and tests; codexengine guards, doc and tests; `shuttleparity` producer; the `pattern/PATTERN-engine-parity.md` bullet → G-D11, with the parity background note forced by the engine-keyed guard.
- orchrole files removed, `orchrole.go` embeds, `markers_test`, orch-role.md and the role-chases, run-calls, slack and triage rewrites → G-D5.
- `beam-template-triage-agent.md` edits → G-D5 (role-triage's full-stamped rules).
- orchengine prompt, state, watcher, watcher_compact and resumecontext; orchcli paths and start; their tests → G-D5 (the level line and the Autonomy seam are gone).
- beamcli `pr` and `describe` help text → G-D5.
- docs/overview.md, the two glossaries, PATTERN.md, `PATTERN-autonomy-table.md`, `PATTERN-autonomy-module.md` → G-D13.

**Per Goal point**
- G-D11 is built by the changes above, except the deny rules on Codex: see F1.
- G-D12 is built by the answerer.go settle and mailbox changes, item_test.go and answerer_test.go, and the stopclass row.
- G-D5 is built by the orchrole, orchengine, orchcli, beamcli help, kind-stencil and triage-agent stencil changes.
- G-D13 is built by the overview, glossary and pattern changes.

No change traces to no Goal point.

**Findings**

F1 — MEDIUM, scope
- **Location:** `internal/shuttleengine/codexengine/guards.go#guardInputs` (readOnly).
- **Summary:** G-D11 asks for the launch's guard to be applied by claudeengine and codexengine with deny rules for any write outside the verdict file. A read-only Codex launch carries the shell rows alone and no refusal of an `apply_patch` write, so an answerer whose `beam.answerer` resolves to a Codex model may write any file. No `Pattern-Departure:` trailer covers the gap.
- **Evidence:** the decision record's Goal, "applied by claudeengine and codexengine) with deny rules for any write outside its verdict file", and its Review criterion "Its launch carries the shell guard and deny rules that refuse … any write outside its verdict file". In the diff, `internal/shuttleengine/codexengine/guards.go` (the readOnly comment) and `codexengine/doc.go` both state "Codex has no deny of a path other than the output files". `codexengine/sandbox.go` and `command.go` show Codex runs in a workspace-write sandbox with writable roots, a possible place to bound writes.
- **Fix direction:** bound a ReadOnly Codex launch's writes, for example through its sandbox's writable roots. Otherwise refuse to start a ReadOnly spec on Codex, so the question goes on to the orch.

No tool calls made, and I created no throwaway repositories.
