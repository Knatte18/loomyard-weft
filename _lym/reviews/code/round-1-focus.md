---
round: 1
focus:
  - "Scope against the Goal: the record holds only a Goal (config, `_tenter/` policy and board). List every place a run session is refused a write to the written hub's config, tenter policy or board, and settle which of them a run of the owning hub must pass and whether the diff reaches each. Start from `internal/configcli` (`hubWriteRefusal` callers, `preset.go`, `reconcile.go`, the worktree-layer autonomy-cells and board-setting checks), `internal/boardengine` (`IsRunAgentSession` callers such as `UpsertTaskWithRecord`, park checks), `internal/boardcli/serveopen.go` and `internal/shellguard`."
  - "Authority boundary of `internal/sandboxhub`: check which config layers `recordedSandboxes` reads `creel.sandbox_hubs` from, who may write each of them (including a run that already passes on a sandbox hub and writes that hub's `creel.yaml`), and whether the identity inputs (strand-name shortname, `ReadShortname` with its ignored result, the hubregistry lookup by shortname) can name a different hub than intended."
  - "Error and absence paths: trace `RunMayWrite` and both callers when the machine record, shortname record or `creel.yaml` is missing, unreadable or invalid, and compare what the refusal says and which way forward it gives with what the code and the package docs claim, in both `refuseTaskCreation` and `hubWriteRefusal`."
  - "Text that states the old rule: check `internal/boardengine/outsidesteps.go` (its steps warning), the Steps-outside-a-run section of `internal/boardengine/doc.go`, `plugins/ly/skills/board/SKILL.md`, the guard docs in `internal/configcli`, `internal/creelconfig` and `internal/boardcli`, and `docs/overview.md` (including any module or package map that should name `internal/sandboxhub`) against the behaviour after this diff."
  - "Tests: settle whether the board and config tests exercise the real wiring (`sessionOf` in `boardcli`, `realHubWriteGuard` in `configcli`) or only injected fakes, and whether the fixture change in commit e26eb565c leaves the existing `prime` rows of `TestDispatchLayers` checking what they did before."
---

Seed for round 1, set from the committed diff `3880c112b..HEAD` and the decision record.
The record's Scope, Decisions, Constraints and Acceptance criteria are empty, so the Goal block is the whole answer key.
