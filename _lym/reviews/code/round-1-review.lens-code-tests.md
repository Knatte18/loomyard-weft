```yaml
lens: code-tests
outcome: reported
```

Code-tests lens: which test pins each critical behaviour the diff adds, and which new assertions are narrow or on static prose.

**Per critical behaviour, the test that pins it**
- **The piecer stencil's engine block resolves for the launch's engine** (`PiecerPrompt` switched to `stencilstore.ReadForEngine`). If it broke, the fill would fail, no piecer would start, and every stop would go to the orch.
  - Pinned for Claude by `TestPiecer_RunNotice` (`internal/dobbyengine/piecer_test.go`). Its rows check `len(p.shuttle.started) == tt.started`, which fails when the prompt does not render.
  - Pinned for every registered engine, Codex included, by the parity producer `buildPiecer` (`internal/shuttleparity/producers_test.go:386-405`). It calls `PiecerPrompt` once per engine.
  - `TestStencils_EveryEngineBlockHasACopyPerEngine` (`contracts/stencils/engineterms_test.go`) pins that both engines have a copy of the block.
- **The nudge verb's command waits half of `beam.piecer_timeout_min` and renders as `--wait-reply --timeout 5m0s <agent>`.** Pinned by the new first assertion in `TestPiecer_RunNotice` (`piecer_test.go:312-313`): a ten-minute harness against the literal `5m0s`, so the expected value is independent. A wrong wait corrupts no record or run state, so it is not critical anyway.
- **Behaviours with no test:** none of the diff's critical behaviours lack one.

**Findings**

1. LOW, consistency. `internal/dobbyengine/piecer_test.go:313`. The new assertion string "Run `nudge` in the foreground with the Bash tool's `timeout` at 3600000" checks the static prose of `contracts/stencils/beam/beam-template-piecer.md:47` and of `contracts/stencils/engine/claude/foreground-timeout.md`. The rubric's Test economy list counts a new assertion on a stencil's static prose as a finding. It adds no coverage:
   - The include's resolution is already pinned by the row's `started` count (`piecer_test.go:305-306`).
   - The parity producer `buildPiecer` (`internal/shuttleparity/producers_test.go:388`) already renders the prompt per engine.

   Fix: drop that string from the `want` list and keep only the `lym creel post --wait-reply --timeout 5m0s <agent>` assertion, which checks Go-filled text.

No narrow tests were added: the new assertions sit inside the existing broad table test `TestPiecer_RunNotice`.

No throwaway repositories created.

Tool calls:
1. Read `internal/shuttleparity/producers_test.go:360-420` (`buildPiecer`) and `internal/dobbyengine/piecer_test.go:280-330`. My context held only the grep hit for the parity producer and the diff hunk of `TestPiecer_RunNotice`, not the per-engine render or the row's `started` check.
