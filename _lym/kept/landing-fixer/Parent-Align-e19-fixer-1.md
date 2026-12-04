verdict: fixed

## Parent changes

- `contracts/orchrole/orch-role.md`, `contracts/stencils/loom/loom-template-arbiter.md`, `internal/loomcli/decision.go` (help text) and `internal/loomcli/doc.go`: the parent adds the rule that no call or in-scope ruling asks for a whole tmux-tier run under the `go` scoper, with "under `autonomy: full`, always name that narrower run". The merge resolution words it "at autonomy `full`", which matches D1, where `full` keeps its name. It adds no level comparison in Go and no action that D3's table decides, so no conflict and no change.
- `contracts/stencils/loom/loom-rubric-code-review.md` and `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`: these add review and upkeep rules about tmux-tier runs and farm skips. They are independent of autonomy level, so no conflict.
- `internal/dobbyengine/template.yaml`: the parent extends the `gate_host` comment for the upkeep gate key. The merged file keeps the record's new level names (`off`, `halts`, `full`) in the `autonomy`, `gate_hold_factor`, `gate_hold_min` and `halt_chase_min` comments, as D1 requires. No conflict.
- `docs/overview.md`: the parent adds `gate.farm.slots`, `gate.farm.toolchains`, the shared-build-on-farm wording and the Finalize pre-verify flow. None of these touch the autonomy section or the rendered table block that D5 checks. No conflict.
- `internal/beamcli/dobbyintake_realgithub_test.go` and `internal/hubissues/hubissues_realgithub_test.go`: the parent adds a real-GitHub test of the intake listing over a pinned issue. It calls `unrecordedOpenIssuesOf` and `intakeagent.ListedIssue`, which this branch leaves unchanged. The intake stays the prime dobby's job, as D7 says. No conflict.
- `cmd/lym/filelength_test.go`: the parent lowers the length ratchets for `internal/landingshed/finalize.go` (1722) and `internal/loomcli/decision.go` (2372). Both merged files are exactly those lengths, and the `parent-align` gate passes. No change.
- `internal/configreg/configreg_test.go`, together with the farm, gate, gateslot, landingshed, lymdirs, testkit, docs and PATTERN changes for farm toolchains, the shared farm build, Finalize pre-verify and gate-host placement: these are independent of the autonomy levels, the settlement table and triage cadence. No conflict.

## Fixes
