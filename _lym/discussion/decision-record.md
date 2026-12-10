## Goal

```markdown
## Aim

Bring `internal/gatecli`'s task-gate tier1 time under its 20 s target,
as ranks 1 and 4 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` lay out
(sections "internal/gatecli" and "Farm tests: cost and options").

## The change

- Mark the four farm-rig tests for the landing key only, the report's recommended row:
  they leave every task gate and still run in the landing gate.
  The five light farm tests stay in the task gate.
- Shorten the injected waits the non-farm flows wait out, the 4 s join cap and the 3 s and 1 s timeouts,
  in `TestGateTest_DetachedRun_FrontLifeCycle`, `TestGateTest_LiveFlowsOverOneHub` and the flows like them,
  keeping every row that must time out on a unit it reaches at once.
- `TestRunBuild/AFailedBuildIsNotRerun` in `internal/gatecli/tierrun_test.go` failed at a load of 16.6
  with "build exceeded timeout_min 200ms" (call A01 of the report):
  its rows that must not time out compare real time with a 200 ms bound a loaded machine reaches,
  which `pattern/PATTERN-test-speed.md` forbids.
  Give those rows a bound of a minute and keep the short unit only for the row that must time out.

## Measure

Before and after, per the report's last ranked note: two tier1 calls a side with `--gate` naming the task key,
the package alone, the hub's gate status read before each call, figures in the change description.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-10b2e5 -->
- Ruled by arbiter on 2026-12-10, on finding F3, at round 1 at Code-Bouncer of run ts-gatecli-task-gate: Accept the gap. Ranks 1 and 4 are built as the board entry asks, with rank 4's 3 s timeout row kept per PATTERN-test-speed. The after figures, measured at a load near 30, are reported in the change description as the Measure section asks. The fixer changes no code for F3, and later rounds do not raise it again.
  Follow-up work outside the run, filed as the board note ts-gatecli-task-followup-10b2e5 (Re-measure gatecli task-gate tier1 at a quiet load).
<!-- /lym:ruling arbiter-r1-10b2e5 -->

<!-- lym:ruling arbiter-r2-d5516f -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 2 at Code-Bouncer of run ts-gatecli-task-gate: Accept the gap, as ruling arbiter-r1-10b2e5 does for round 1's F3. Ranks 1 and 4 are built as the board entry asks, and the after figures, taken at a load near 30, stand in the change description as reported. The re-measure at a quiet load is already filed as board note ts-gatecli-task-followup-10b2e5. This leaves no fixer work.
<!-- /lym:ruling arbiter-r2-d5516f -->
