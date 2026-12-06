```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced everything outside the changed lines that reads, calls or describes each change.

**Per change, the set found:**

1. **`stopAndConclude` added; the verdict path in `concludeWait` now runs `stop` (`Run.Stop` or `StopStrand`) before concluding.** Covered.
   - Seam: `AgentShuttle.StopStrand` (`internal/sheddriver/agentshuttle.go:60-61`, `:95-96`) and `AgentRun.Stop`. Signatures are unchanged.
   - Callees: `shuttleengine.Run.Stop` (`internal/shuttleengine/stop.go:49-74`) leaves a terminal record alone, because `updateRunState` turns `errLeaveRunRecord` into nil (`rundir.go:261`). It then removes the strand. `Runner.StopStrand` (`stop.go:162-171`, `recordStop` at `:213`) does the same.
   - The change goes through shuttle's stop verb, as `pattern/PATTERN-shuttle-provider-seam.md` "Shuttle stop" (lines 78-82) requires.
   - Callers of `NewTacklerCall` (`internal/loomcli/drivewiring.go:342`, `internal/battencli/drive.go:340`) see the same envelope and error contract, so nothing changes for them.

2. **The verdict-on-disk branch of `settleExisting` now runs `StopStrand(attempt.StrandGUID)`.** Covered.
   - Same seam. `internal/battencli/cancelcmd_test.go:207-208` reads `TacklerMarker` and stops through its own path, which this change leaves alone.

3. **The stencil the tackler runs under** (`contracts/stencils/shed/shed-template-tackler.md:105`, "Write the verdict last, then end your turn.") Covered.
   - A stop after the verdict file appears cannot cut off a case brief, which the stencil has written before the verdict. No stencil change is needed, and the diff makes none.

4. **The `doc.go` "The tackler" section** (`internal/sheddriver/doc.go`, the two added lines after "The stop is handed back with the cause…") Covered.
   - It describes the new behaviour. Other docs that mention the tackler say nothing about its strand's lifetime, so none goes stale: `docs/overview.md:360,2003-2006`, `pattern/PATTERN-shed-driver.md:13,48,153`, `docs/reference/weaving-glossary.md:116`, `contracts/orchrole/role-cold-agents.md`, `role-triage.md`.

5. **The test fake: `agentFake.runStops` removed, a `live` map added.** Covered.
   - No other file reads `agentFake.runStops`. The fake is declared only in `internal/sheddriver/tackler_test.go`.
   - `internal/shedarbiter/call_test.go:38,120,1699,1725` has its own `runStops` on its own fake, so this diff leaves it alone.

6. **Commit messages and departures** (commit f87aee563). Covered.
   - The `Root-Cause:` trailer names the defect the diff removes: the concluding branches of `concludeWait` and `settleExisting` ran no stop.
   - There is no `Pattern-Departure:` trailer, and none is needed.
   - No PATTERN changes are declared, and the diff touches no `PATTERN.md` or `pattern/` file.
   - The diff touches no stencil, so "Stencil wording" does not apply.

**Findings:** none.

Outside this lens: the removed `runStops`/`wantStops` assertion has no `Loosened-Check:` trailer. That belongs to the tests lens and the handler.

Tool calls:
1. Grepped for `runStops`/`wantStops`/`agentFake{` users outside the test file, and for markdown docs naming the tackler. My context did not show whether other files read the removed fake field or describe the tackler.
2. Listed the markdown files outside `_lym`/`.lym` that mention the tackler, and their strand lines. This found the stencil and doc set that call 1 had cut short.
3. Grepped the tackler stencil and the orch-role, pattern, overview and glossary docs for strand, stop and end-turn wording. My context did not hold their text.

I created no throwaway repositories.
