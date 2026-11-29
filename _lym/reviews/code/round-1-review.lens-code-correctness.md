```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I took one concrete case through each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and whether it is correct**

1. `stageReporter.start`, nil receiver → returns a no-op end. Correct.
2. `stageReporter.start`, quiet 0 on a frozen clock → the timer fires at once. `name(false)` sees an empty stage and writes nothing. Each later `report` writes at once. The `named` flag under `mu` keeps a stage from being named twice. Correct.
3. `start`, run ends inside the quiet period → `done` closes, the goroutine returns, `end` waits on `finished` and clears `out`. Nothing is written after the run. Correct.
4. `start`, deferred on a refusal path (mutual-exclusion envelope) or on the `--part` path → the defer runs on every return. Correct.
5. `report`, called before any `start` (`planContext` from `join-parts`, or any `wireLightweight` verb that never calls `start`) → `out` is nil, so nothing is written. Correct.
6. `report` → repeat ticker interplay: a stage reported at 14.9s past start and a tick at 15s name the same stage twice, 0.1s apart. The tick does not reset when a new stage starts. This is cosmetic and gets no finding.
7. `writeLocked`, stderr is a pipe nobody drains → `Fprintf` blocks while holding `mu`. Every later `report` from the plan checks then blocks. So does `end()`, because it waits on the goroutine stuck in `name`. A stderr that is not drained now hangs the verb; before the diff the verb wrote nothing to stderr. Finding F2.
8. `acquireSlot`, a holder keeps the only slot, slotWait 20ms → `Acquire`'s top-of-loop `ctx.Err()` returns after the deadline. `sleepPoll` wakes on `ctx.Done`. `tryAcquireAny` and `queueTicket` do not block. The deferred `dropTicket` and `os.Remove(waitPath)` leave no ticket and no wait record behind. The deadline ends every blocking step. Correct.
9. `acquireSlot`, unusable gate (`slots: 0`, so `readLimits` fails at once) → the error comes back wrapped as "no gate slot held within 1m0s: gate limits name 0 slots; want at least 1". A config error is reported as a timeout. Finding F1.
10. `acquireSlot`, slotWait 0 with a free slot → `Acquire` returns at its first `ctx.Err()` check and never tries the free slot. `NewSlottedIndex` always sets `typesSlotWait`, so this is only reachable from a hand-built loader. No finding.
11. `load`, slot acquired, `loadEnv` fails → the deferred lease release runs and `scanStage(err)` is reported. Correct.
12. `load`, `packages.Load` fails or times out → `scanStage(err)` is reported and the caller scans. Correct. On success `referenceChecksStage` is reported.
13. `scanStage(err)` → only reached with a non-nil `err`. Correct.
14. `NewSlottedIndex`, nil slots → `goListLoader{timeout: typesLoadTimeout, progress}`. This matches production's `defaultTypesLoader` plus progress. It no longer follows a test binary's swap of `defaultTypesLoader` (planglyph's `testmain_test.go:28`), but no test calls it with a nil pool where a load runs. No finding.
15. `index.Validate`, `ValidateFormat` and `ValidateRework` with nil progress (built by `NewIndex`) → `Progress.Report` is nil-safe. Correct.
16. `index.ValidateFormat` stage order: after the load reports `referenceChecksStage`, these still run under that name: the rest of `validateFormatAfter`, `CheckCardFabricReference` and `CheckFabricVocabularyName`. The next name is `editTestFileStage`. The name is stale, but over cheap checks. Finding F3.
17. `ValidatePlan`, `ValidateReworkPlan` and `planContextFindings` → each `Report` comes right before the work it names. The rename-tool loop runs under `doneCardStage`, which is cheap. Correct.
18. `Progress.Report`, nil receiver → drops the stage. Correct.
19. `TestGlyphChain_CallerCoverage`, held-gate row → the loader runs on the test goroutine, so appending to `stages` without a lock is safe. Without the bound, Acquire would never return and the row would hang. Correct.

**Findings**

- F1 — LOW, design, `internal/planglyph/typesload.go` (`acquireSlot`, the `fmt.Errorf("no gate slot held within %s: %w", …)` line). Every `Acquire` error gets the timeout wrapper, not just a deadline. A failure of `prepare` (directory create), `readLimits` (unreadable gate.yaml or `slots: 0`), `lockIsHeld`, `outranked`, `tryAcquireAny` or `queueTicket` is reported as "no gate slot held within 1m0s". That text reaches both the Warn log and the stage line from `scanStage`. Evidence: `internal/gateslot/pool.go:140-185`, where `Acquire` returns those errors at once, never after a wait. Fix: wrap with the bound only when `errors.Is(err, context.DeadlineExceeded)`.
- F2 — LOW, design, `internal/loomcli/validateprogress.go`. `writeLocked` is reached from `report` and `name` with `mu` held. A blocked stderr write stalls the plan checks that call `report`, and `end()` blocks on `&lt;-finished` behind it. Evidence: validateprogress.go `report` (`defer r.mu.Unlock()` around `writeLocked`) and `end`'s `&lt;-finished`.
- F3 — NIT, design, `internal/planglyph/index.go`, `ValidateFormat` and `ValidateRework`. These work runs while the reporter still names "caller-uncovered and delete-before-reference checks over the loaded packages" or the scan stage: everything in `validateFormatAfter` after the load, plus `CheckCardFabricReference` and `CheckFabricVocabularyName`. Evidence: the index.go diff (the `i.progress.Report(editTestFileStage)` placement) and the typesload.go `l.progress.Report(referenceChecksStage)` in `load`.

Tool calls:
1. `grep defaultTypesLoader` and `go func` in `internal/planglyph`: to check whether the nil-pool `NewSlottedIndex` change bypasses a test-swapped loader, and whether the loader's progress callback can run concurrently. My context lacked both.
