```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to a goal point of the board entry (code-scope lens).

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds two work points, and the record has no `Added after Discussion` entries.
- **G1:** under autonomy, a raddle proposal goes to the run's parent for approval instead of approving itself. The parent answers approve or names what to change, and `lym loom raddle-approve` runs on that approval.
- **G2:** with autonomy off, the operator's own approval keeps working as today.

**Per change**
- **C1 — the settlement table's raddle row reads `orch` at halts and full, with its text reworded** (`internal/stopclass/actions.go:239-245`, `stopclass_test.go:151`, overview table row `docs/overview.md:2375`). Traces to G1. The overview row is forced by PATTERN-autonomy-table's rendered-overview rule.
- **C2 — the new parent mode: `RaddleModeParent`, `AwaitsApproval` and `RaddleModeAt`** (`internal/loomengine/raddletable.go:36-61`, `TestRaddleModeAt`). Traces to G1. The level-off branch of `RaddleModeAt` builds G2.
- **C3 — the parent-mode prompt text, with the shared `raddlePresentRules` taken out of the interactive text** (`raddletable.go:63-97`). Traces to G1: post to the parent expecting a reply, revise on a requested change, approve only on the parent's approval. Taking out the shared text is forced so the two modes share one wording.
- **C4 — the return note in parent mode names the parent** (`raddletable.go:107-121`). Traces to G1.
- **C5 — the `RaddleWriteDeps.Mode` seam replaces `AutoApprove`, and `firstMode` is removed** (`internal/loomshed/raddlewrite.go:31-33,82-84`, `internal/loomcli/raddlewiring.go:119-149`, `wiring.go:1087`). Traces to G1: the mode now depends on the autonomy level. The renames in `shedrecipe/entries_raddle.go`, `fixture_test.go`, `testkit/envkit/envkit.go`, `battencli/wire_seams_test.go` and `raddlewrite_test.go` are forced by it.
- **C6 — `AwaitsApproval` used in Raddle-File's approval match, Raddle-Write's clear-on-return and the `StoreCold` skip** (`internal/loomshed/raddlefile.go:234`, `raddlewrite.go:108,135`, `raddlewiring.go:165`). Traces to G1: Raddle-File files only an approved proposal.
- **C7 — autonomy no longer forces `loom.raddle.auto_approve` on**: the loom case is dropped from `autonomySettingLookup`, `ApplyAutonomy` turns the key off outside the setting verdict, and `AutonomyForcedSetting` is narrowed (`internal/loomcli/autonomy.go`, `internal/loomengine/config.go:552-571`, with their tests). Traces to G1, which removes the self-approval, and keeps G2's off behaviour. `ApplyAutonomy` now forces the key off, but nothing in production reads `cfg.Raddle.AutoApprove`. That makes it an edit forced by C1's verdict change, not new behaviour.
- **C8 — the verbs' wording**: the waiting notice, the note, the refusals' way forward and the cobra help name the approver (`internal/loomcli/raddleverbs.go`, with the new `raddleverbs_test` subtest). Traces to G1.
- **C9 — the orch's role**: it reads whose approval the waiting line names, and answers the ask itself with approve or a change (`contracts/orchrole/orch-role.md:148-149,229-243`). Traces to G1, where the parent answers approve or names what to change.
- **C10 — docs and comments**: `docs/overview.md:1304-1305,1762`, `internal/loomengine/template.yaml:3`, `contracts/stencils/raddle/raddle-template-agent.md:22`, and the doc comments on the changed symbols. Forced by C1, C2 and C5.
- **C11 — the integration test checks the wired mode** (`internal/loomcli/autonomy_integration_test.go`). Forced by C5 and C7, since the old assertion read the forced key.

**Per decision**
- **G1** is built by C1–C9, with C10 and C11 forced by them.
- **G2** is built by the level-off branch of `RaddleModeAt` (C2), and C7 leaves the key in force at off. `TestRaddleModeAt` (Off rows) and the integration test's off row pin it.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does, and both goal points are built. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none, since the inherited context held the decision record, the diff and the commit message. No throwaway repositories were created.
