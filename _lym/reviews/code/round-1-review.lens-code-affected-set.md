```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. `detachRequest.Strand`, the new `strand` key in `request.json` (`internal/gatecli/detachrun.go:112`, written at `detachfront.go:818`).
   - Readers: `readRequest` and `endStrayLine` (`detachfront.go`), the runner (`detachrun.go`), `cardfixer.go`, and the new `callSpan`. The key is `omitempty`, and no reader refuses an unknown key, which `PATTERN-tolerant-records` requires. Covered.
   - Tests that build requests (`cardfixer_test.go:42-51,287`, `detachrun_test.go:32-53`, `test_integration_test.go:1775`) use struct literals and still compile with the field absent. Covered.
   - Docs: `gatecli/doc.go:864` was updated. No other doc, spec or fixture describes the request's keys; the `request.json` mentions under `docs/research` are other formats. Covered.
   - `PATTERN-sole-parsers` lists no detach request format. Not affected.
2. `CallWaitsIn` and `callSpan`, new in `internal/gatecli/detachspans.go`.
   - Callers are `loomcli/gatewaits.go` and `webstercli/wiring.go:207`, so production `main` code reaches them (`PATTERN-test-only-code`). Covered.
   - Path: it reads `gateslot.WaitDir` plus `detachDirName`, the same as `detachKeyDir` (`detachfront.go:413`) (`PATTERN-lym-files`). Covered.
3. `Runner.SetGateWaits` and the `gateWaits` field (`shuttleengine/gatewaits.go`, `run.go:65`).
   - The package doc (`shuttleengine/doc.go:68-71`), the `observePause` doc (`wait.go:499`) and the `Run.deadline` field comment (`run.go:354`) were updated. Covered.
   - The `gateWaits` field in the `Runner` struct has no comment, while every sibling field carries one. Not covered: finding F2.
4. A run deadline that now leaves out gate waits (`observePause`, `wait.go:535`).
   - Parallel deadlines that callers keep for shuttle sessions exclude only pause and usage-limit waits: tackler (`sheddriver/tackler.go:355-367`), arbiter (`shedarbiter/call.go:232`), intake (`intakeagent/agent.go:188`), dobby tidy (`dobbyengine/tidy.go:54`), autonomy answerer (`autonomyengine/answerer.go:381`) and gate fixer (`gatefixer/await.go:157-164`).
   - Of these sessions, the gate fixers make long gate calls (`contracts/stencils/gatefix/gatefix-body-card.md` runs `lym gate test`). Their runner, `gatecli/cardfixer.go:143`, is not wired, and their own deadline in `gatefixer/await.go` excludes usage waits only. Not covered: finding F1.
   - The other sessions in that list make no gate calls I found. Not affected.
   - `PATTERN-daemon-wakeups`: no new wait loop is added; the shuttle Wait tick is unchanged. Not affected.
5. Loom wiring (`loomcli/gatewaits.go`, `wiring.go:724`): loom's runner also drives the burler engine (`wiring.go:753`), so Code-Review and burler fixer sessions under loom get the reader. Covered.
6. Webster hub wiring (`webstercli/wiring.go:207`). Covered.
7. Rules:
   - The constraints section declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".
   - The `b3085bb43` commit carries no `Pattern-Departure:` trailer. Its `Root-Cause:` trailer names the missing exclusion source in `observePause`, which the diff adds.
   - The diff changes no stencil.

**Findings**

- **F1.** Severity MEDIUM, class `design`.
  - Location: `internal/gatecli/cardfixer.go:143`, with `internal/gatefixer/await.go:157`.
  - Summary: a cold gate fixer's session is still timed against its full wall time while it waits on its own `lym gate test` calls. Its shuttle runner never gets `SetGateWaits`, and the gatefixer await's own deadline excludes only usage-limit waits. The board entry asks to leave time spent waiting on a running gate call out of the session limit, without restriction.
  - Evidence: `cardfixer.go:143-147` (no `SetGateWaits`), `gatefixer/await.go:157-164`, and `contracts/stencils/gatefix/gatefix-body-card.md`, a fixer stencil that runs `lym gate test`.
- **F2.** Severity LOW, class `consistency`.
  - Location: `internal/shuttleengine/run.go:65`.
  - Summary: the new `gateWaits gateWaitReader` field of `Runner` has no comment. Every sibling field in that struct carries one, for example `pause` directly above it.
  - Evidence: diff piece 003, the `run.go` hunk at lines 61-68.

**Tool calls**

1. Grep for `request.json` and `detachRequest` readers, test literals and docs: the context lacked the request shape's readers outside the files already read.
2. Grep of the `pattern/` backgrounds for detach, observePause and gatecli: the context lacked the background texts.
3. Grep for docs stating what the run deadline counts: the context lacked docs outside the diff.
4. Read of `sheddriver/tackler.go` and `agentshuttle.go`, plus a grep for `UsageLimitWaitWithin` callers: the context lacked the outer deadlines that mirror the run deadline.
5. Read of loom's `segmentAssistBounds` and `chairAwaitCap`: to check whether loom's chair has an outer bound that also needs the exclusion.
6. Read of `gatefixer/await.go` and a grep of the fixer stencils for gate calls: the context lacked the fixer's deadline and its use of gate calls.

No throwaway repositories were created.
