```yaml
lens: code-affected-set
outcome: reported
```

Task: review only what the diff forces outside the lines it touches (lens code-affected-set).

## Affected set, per change

1. **`parkWaitCap` renamed to `callerWaitCap`, now also the plan index's slot wait** (`internal/loomcli`)
   - `cli.go:239` caller: covered.
   - Both engines' `KeepWarmCaps`, which feed it: **not covered** (F1).
   - Verbs that reach `c.env.PlanIndex` on this path:
     - `validate-plan` in every mode: covered, apart from F1 and F2.
     - `join-parts`: **not covered** (F3).
     - `validate-discussion`: resolves glyphs only, runs no type load, so unaffected.
   - Stencils that tell an agent to run the verb: **not covered** (F2).
   - `PATTERN-daemon-wakeups`: the wait takes its cap from the resolver. Its park-wait entry is still right.
2. **`NewQueuedIndex` added, nil `slotWait` in `NewSlottedIndex`**
   - `loomcli/wiring.go:684` and `:827`, `webstercli/wiring.go:163` and `:300`: they compile and keep one minute, as the change description says.
   - `wiring_test.go:289` `DeepEqual`: covered by the nil default.
   - `gateslot/doc.go:118` (non-tier holders): still true.
3. **New `reference-scan-only` check**
   - Covered: `planglyph/doc.go`, `loom-plan-checks-spec.md`, `validate.go` `reportPlanFindings`, the plan gate's informational file, `PlanGateFindings` (drops informational findings), `LensReviewOnly`, `ValidatePart`, `webstercli/validate.go`.
   - No list of check IDs needs the new one.
   - `ValidateDispatch` runs no type load, so it is unaffected.
   - Plan-Write self-check stencil: **not covered** (F5).
4. **`memberReferences` and `loadTypedReferences` signatures**: both callers updated. Covered.
5. **`baselineOf` now also returns the tier**: all four callers updated. Covered.
6. **Baseline record keys `counts_source`, `cpu_source`, `landed`**
   - Tolerant read and rewrite through `internal/state`: covered. Sole parser and writers unchanged.
   - `gateslot/doc.go`: covered. `packageCostRow` embeds the baseline, so `lym gate report` shows them.
   - `gatecli/doc.go:892-898`, the report's key documentation: **not covered** (F4).
7. **Cost finding line and `CostOverrun.Origins`**
   - Covered: `budgetdoc.go`, `PATTERN-test-speed.md`. The line's prefix is unchanged, so its readers still find it.
8. **Refusal of explicit targets, `passingOutputWords`**
   - `gatecli/doc.go`, `tiers_test.go`: covered.
9. **`lym gate test` help**
   - No test or stencil I found asserts the removed lines. `cardverify.go:45` keeps the prompt cache reason in its own text.
10. **PATTERN declarations and trailers**: the directive declares no PATTERN change and the commits carry no `Pattern-Departure:` trailer. Nothing to check.

## Findings

**F1 — BLOCKING, design — `internal/loomcli/wiring.go:399`**
- **Summary:** when the default engine is Codex, `validate-plan` never gets a gate slot, even when one is free, so every plan is judged by the weaker scan.
- **Evidence:**
  - `codexengine.go:434` returns 0 for both caps.
  - `shuttleengine/engine.go:178` defines a zero cap as "a caller blocks to its end".
  - `keepwarm.go:71` passes the zero on with no fallback, and `callerWaitCap` (`parkwait.go:56-61`) returns it.
  - `typesload.go:175` then builds `context.WithTimeout(ctx, 0)`.
  - `gateslot/pool.go:168` checks `ctx.Err()` before its first try, so the acquire fails at once.
- **Before the diff:** the wait was a fixed minute. This is a regression, and the opposite of goal item 3.
- **Prior art:** `gatecore/detach.go:130` treats a cap of 0 as uncapped.

**F2 — MEDIUM, design — `contracts/stencils/loom/loom-fragment-self-check-plan.md:8`**
- **Summary:** the stencils that send an agent to `validate-plan` name no Bash timeout, and the longer wait no longer fits the default one.
- **Evidence:**
  - `claudeengine/command.go:135` says `BASH_DEFAULT_TIMEOUT_MS` is left at Claude Code's default, which is two minutes.
  - The slot wait is now 250 s by default, plus up to 3 minutes of load.
  - The same gap stands in `loom-template-part-writer.md:66` and `:81`, and `loom-template-parts-chair.md:43` and `:79`.
- **Effect:** on a busy hub, a call that names no timeout is cut off or moved to the background before the slot wait ends.
- **Fix direction:** the engine fragment `foreground-timeout` already holds the needed words.

**F3 — MEDIUM, design — `internal/loomcli/joinparts.go:119`**
- **Summary:** `join-parts` can now wait one full keep-warm cap per part, so the chair can block for several times the cap.
- **Evidence:**
  - `loomshed/partcheck.go:226-227` calls `ValidatePart` once per part over the same index.
  - `typesload.go:92-95` starts a new wait of the full cap for each load.
- **Rule:** `PATTERN-daemon-wakeups` bounds a wait an agent blocks on by the resolver's cap. With four parts the bound goes from 4 minutes to over 16.
- **Not reflected:** the change description says only that `validate-plan` waits longer.

**F4 — LOW, consistency — `internal/gatecli/doc.go:896`**
- **Summary:** the package doc of `lym gate report` lists the baseline's `counts_lowered_by` and `cpu_lowered_by`, but not the new `counts_source`, `cpu_source` and `landed`.
- **Evidence:** `gatecli/doc.go:892-898`, against `packageCostRow` in `report.go`, which prints the whole `TierBaseline`. The change description says the report shows them.

**F5 — LOW, design — `contracts/stencils/loom/loom-fragment-self-check-plan.md:12`**
- **Summary:** the self-check text says findings come under the failure envelope and to stop at exit 0, so a writer has no cue to read `reference-scan-only`, which arrives in the ok envelope.
- **Evidence:** lines 12-13 of the stencil, against `loomcli/validate.go` `reportPlanFindings`, which puts informational findings in the ok envelope. The spec's way forward, to run the verb again, is not in the text the writer follows.

## Tool calls (5)

1. Search of `KeepWarm` callers, zero-cap handling and mentions of `validate-plan` in stencils and docs: the manifest held only the two engines' caps and the loom call sites.
2. `Pool.Acquire`, plus readers of the baseline and finding keys and of the removed help lines: not in the manifest.
3. `gatecli/doc.go` report section, `PATTERN-gate-slot`, `docs/overview.md`, `loomcli/doc.go`, `gateslot/doc.go` holders: these docs describe the changed behaviour and were not read.
4. The self-check stencil, `loomshed/partcheck.go` `JoinParts` and `NewPartAccept`, and the drift verb's use of the cap: one hop past `joinparts.go`.
5. Bash timeout settings in `claudeengine`, and the stencils that name a timeout: needed to judge the longer wait.

I created no throwaway repository.
