```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix set's agreement with its surroundings, and rerun each set-based finding's search.

Unchecked sets: none.

I reran these searches over the changed tree:
- **F4:** No `325` is left in `internal/loomcli`, `docs/research/README.md`, the deep-analysis study directory or `_lym/landing/summary.md`.
- **F9:** `LYM_SHUTTLE_CLAUDE` appears only in the `verbsStubClaudeEnv` const at `internal/loomcli/smoke_helpers_test.go:114`.
- **F10:** No `task1`, `pusherTask1Registration` or `loomcli-pusher-task1` is left in `internal/loomcli` or the landing summary. The two `task1` hits in `docs/research/speed/tier1-test-revision-2026-11-06/report.md` are past measurements the change does not reach.
- **F5:** No `RunOwnerVerdict`, `forgeRaddleRun` or loomcli `OwnerVerdict` reference is left. The `OwnerVerdict` hits are `internal/battenshed`'s own type and are unrelated.
- **F11:** `smoke_test.go` and `smoke_prebootstrap_integration_test.go` show no diff against `3e7486a84`. The remaining diffs of `smoke_driverstrand_test.go` and `smoke_helpers_test.go` hold the registration code only, with no tier or subtest-name wording.
- **F1, F2, F6:** No "drops one step", "Steps dropped", "fold saved few", "one template serves", "marks it a beam" or "keep only what proves" text is left in the summary, the report, the README or the loomcli tests.

Twins I checked:
- The `verbsStubClaudeEnv` doc now agrees with the summary's Registrations bullet.
- The rise in report.md lines 37–38 agrees with the summary's Git processes bullet and with the README entry.
- The new wiring doc's own-copy list matches the step bodies: `wiringPlanReviewSkip`, `wiringHardenerRecipe` and the risk budget steps call `wiringPairHub`, and the webster step calls `hubLocation`.
- Both lint-family doc comments name the CRLF step.

no findings

Throwaway repositories created: none.

Tool calls:
- One grep and git diff run to repeat each set finding's search over the committed tree. My context held the files only as edited, not the repository-wide search results after the commits.
