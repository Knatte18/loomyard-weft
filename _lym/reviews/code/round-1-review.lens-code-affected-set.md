```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I found what reads or describes it and checked whether the diff keeps that set right.

## The changes and what each one reaches

1. **New config keys `beam.triage_agent` and `beam.triage_agent_timeout_min`:** the set is `beamsetting`, `dobbyengine` `ConfigSpec`, `LoadConfig` floor, `template.yaml`, `config_test.go`, the excluded keys in `landingshed/finalize.go`, `role-autonomy.md`, `docs/overview.md` and `dobbyengine/doc.go`. All are covered. The new files hold the same places as the piecer's keys (grep).
2. **New stopclass rows `triage-agent-start`, `triage-agent-darn` and `triage-agent-skip`:** the set is `actions.go` (rows and order), `stopclass_test.go` and the `&lt;!-- lym:autonomy-table --&gt;` block in `docs/overview.md`. All three rows are added to the overview block. `role-autonomy.md` is filled through `orchengine.AutonomyTable` at render time, so it needs no edit. Covered.
3. **The `triage` role in `agentconfig`, the stencil registry and the parity producers:** the set is `config.go` roles, `template.yaml` skills (`ly:board` exists under `plugins/ly/skills/board`), `roleOpeningStencils` and the `shuttleparity` producer table. Covered.
4. **`hubevents.decidingCallers` gains `RoleTriage`:** the set is `importance.go`, `hubevents/doc.go`, `hubevents_test.go`, `role-triage.md` and `internal/reportcli/digest.go`, which holds the `lym report digest --important` help and flag text. Not covered: `digest.go` still names only the arbiter, the tackler and the piecer.
5. **New line prefix `[dobby triage-agent]`:** the set is `role-autonomy.md`, `docs/overview.md`, `dobbyengine/doc.go` and `orch-role.md`, which routes the triage line to `role-triage.md`. `[dobby piecer]` has no `orch-role.md` routing either, so the new prefix follows the same practice. Covered.
6. **`hubTriageDeps` takes a new `dirs` parameter:** the set is the caller in `dobbydeps.go:619` and two calls in `dobbyintake_integration_test.go`. Covered.
7. **`runnerAgentShuttle.Start` now delegates to `StartNamed`:** the set is every `AgentShuttle` user in `beamcli`. Behaviour is unchanged and the file-length ratchet entry is lowered to 1481, which matches `wc`. Covered.
8. **`deliversBatched` split into `deliversBatched` and `deliversBatchedAt`:** the set is the callers `batchEvent`, `recordPiecerSettle` and `settleTriageAgent`. Covered.
9. **New `boardengine` `StartTriageRecord` and `RemoveTriageRecord`, with a shared lock path:** the set is `ReadTriageRecord`, the `boardcli` `triageListing` reader (through `hubgeom.TriageRecordPath`) and the `retrocli` reader. All use the same lock suffix. Covered.
10. **New geometry fields `TriageRecord` and `TriageAgentDir`, and the `.lym/beam/triage-agent/` directory:** the set is `hubgeom.DobbyGeometry`, its doc, `PATTERN-lym-files.md` and `lymdirs.TriageRecordName`. `TriageRecord` agrees with `TriageRecordPath`, since both use `DobbyBeamDir` of the worktree and `lymdirs.TriageRecordName`. Covered.
11. **New stencil `beam-template-triage-agent.md` against D4 and `role-triage.md`:** the stencil holds the draft-only rule, no `depends_on`, the never-list, the escalation cases and the report keys. Its settle-yourself refusals add "is parked or carries depends_on", which matches the guard's `triageWaitsRefusal` reasons (`triageguard.go:193-201`). `role-triage.md` re-reads the kept entry for `outsider_text`. The stencil covers that case through the guard's refusal, which it settles as `waits`. Covered.
12. **Orch texts:** the set is `role-autonomy.md` (seat, paragraph and the Releasing-notes skip line), `role-triage.md`, `docs/overview.md`, the glossary and `heddleengine/board-policy.md:37-45`. The board policy text still reads correctly, because the orch at full still bundles the notes of a line that is handed on. Covered.
13. **Declared PATTERN changes:** the directive declares none, and the `PATTERN-lym-files` background edit is consistent with the new directory. **Commit trailers:** the one commit carries none, and none is needed. Covered.

## Findings

- **LOW · consistency · `internal/reportcli/digest.go:54-57` and `:127`:** the `lym report digest --important` help and the flag usage list the deciding callers as "the operator, the orch, the arbiter, the tackler and the piecer, and the agents that settle stops alone". The diff makes the triage agent a deciding caller (`internal/hubevents/importance.go:25-27`), and the triage agent settles no stop. That makes this user-facing description incomplete.
  - Evidence: `internal/reportcli/digest.go:56` and `:127`, read against `importance.go` in the diff.
  - Fix: add "the triage agent" to both texts.

No other member of the affected set is left wrong.

## Tool calls

1. A grep over the repo for the piecer and triage-agent keys, the `[dobby piecer]` prefix, the deciding-caller lists and the skills directory. My inherited context held only the diff and the files in the manifest, not repo-wide readers.
2. A grep for the line prefixes, the autonomy-table markers and the "arbiter, tackler" lists. I needed the readers of the new prefix and of the deciding-caller set outside the diff.
3. A read of `internal/reportcli/digest.go:50-60`, `heddleengine/board-policy.md:34-50` and `orch-role.md:30-45`. I had to confirm whether the texts the grep found are stale.

I created no throwaway repositories.
