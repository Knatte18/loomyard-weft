```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced everything outside the changed lines that the diff's changes force: callers, readers, docs, rules and commit messages.

**Per change, the set found:**

1. **New `gateslot.PrebuiltLostLine` / `FindPrebuiltLost`, read as an unjudged result**
   - `verifytree.Result.PrebuiltLost`, `Unjudged`, `UnjudgedStop`, `UnjudgedAdvice` and `runAndRecord`: covered.
   - `verifytree/doc.go` and `gateslot/doc.go`: covered.
   - `landingshed` `checkResult`, `checkHead` and `gateHaltKind`: covered.
   - `gatecli` `detachRun.endedUnjudged`: covered in code. Its caller `runWithFixer`'s doc comment and `gatecli/doc.go:882` (the cold-fixer skip list) were not updated. Finding 2.
   - Other verify sites, which reach the new flag through `Unjudged()`: `weaverengine/verify.go:206`, `websterengine/verifygate.go:603,646`, `webstercli/verify.go:97`, `landingshed/prreview.go`, `landingshed/parentalign.go`. Their behaviour is covered, but their doc comments still list exactly three kinds. Finding 1.
   - `redfirstdotnet.go:359`: not affected, since dotnet runs use no prebuilt lym.
2. **New `HaltPrebuiltLost` and `Transient`**
   - `handback.go`, `handback_test.go`, `landingshed/doc.go`: covered.
   - `stopclass` (`ActionLandingRerun`) works by the transient verdict through `TransientHalt` and lists no kinds itself: covered.
   - No stencil or doc enumerates halt kinds: nothing missed.
3. **The prebuilt hold and `pruneStore`**
   - `gaterun/doc.go`, the `PrebuildLym` doc, and the `prebuiltRetention` comment: covered.
   - The existing prune test table (the `.partial-1` row) still holds.
   - The rule that lock paths go through `lock` (PATTERN-lym-files) is met through `lock.TrackedFileLockPath`.
   - `farmserve/trim.go` is a second remover of the farm's prebuilt store. It ignores the hold, and it lists `.hold` files as removable cache items. Holistic, not in this lens's list; noted for the handler.
4. **Lost-line emission in `runInvocations` and `RunAttempt`**
   - `gatecli/doc.go:158` and the `RunAttempt` doc: covered.
   - The farm path goes through `farmserve/runner.go:226` `RunAttempt`: covered.
   - `runTierCopies` builds once and turns `PrebuiltLym` off for its copies, so a `--copies` run never emits the line: not covered. Finding 3.
5. **`FixerHead` field and `endSpent` / `judge` / `rebaseAfterParentMerge`**
   - The attempt record's other readers and writers (`fixaccept`, `parentalign`, `aheadalign`, `finalize_queue.holdsFixerChange`) leave `FixerHead` alone, and Go's JSON decoding keeps unknown keys tolerated: covered.
   - Parent-Align shares `fixerRun.judge`, so it now writes `FixerHead` too. It never reads it, which does no harm.
   - Tests: `finalize_gate_test.go` covers it.
6. **The empty-tier move to `emptytier.go` and the ratchet**
   - `tierrun.go` is 929 lines, under the cap, and its entry is removed. `finalize.go` is 1701 lines, matching its entry. PATTERN-file-length: covered.
7. **Commit messages**
   - Two commits carry `Root-Cause:` trailers. No `Pattern-Departure:` or `Loosened-Check:` trailer is needed.
   - A typo in 5a529b4 (Finding 4).
   - The directive declares no PATTERN changes.

**Findings:**

1. **LOW, consistency.** The doc comments of the other verify sites still say a result that judged no code is "a runner crash, a memory pressure stop or a gate config refusal". `Unjudged()` now also covers a lost prebuilt binary.
   - Evidence: `internal/weaverengine/verify.go:144`, `internal/websterengine/verifygate.go:227`, `internal/webstercli/verify.go:8` and its help text at lines 45-48, `internal/landingshed/prreview.go:723`, `internal/landingshed/parentalign.go:127`.
2. **LOW, consistency.** Docs at `internal/gatecli/detachfixer.go` (`runWithFixer`) and `internal/gatecli/doc.go:882` don't mention the lost line. `endedUnjudged` now ends the call with no cold fixer when the run's output holds `PrebuiltLostLine`. The `runWithFixer` comment names only a run whose every failed run crashed, and doc.go:882 lists only `RunnerCrashLine` and `MemoryPressureLine`.
   - Evidence: `internal/gatecli/detachfixer.go:107-110`, `:147`; `internal/gatecli/doc.go:882`.
3. **LOW, design.** At `internal/gatecli/copies.go`, `runTierCopies`, a `--copies` tier run uses the prebuilt lym but never emits the lost line, so the line misses one way a gate run uses the binary. The binary is built once in `runTierCopies` and `run.tier.PrebuiltLym` is set to false, so the deferred `LostPrebuiltLine` check in `runInvocations` never runs for the copies.
   - Evidence: `internal/gatecli/copies.go:55-70`; `internal/gatecli/tierrun.go:735-751`.
4. **NIT, consistency.** At commit 5a529b4, the message says "the transient prebilt-lost halt kind", but the kind is `prebuilt-lost`.
   - Evidence: `git log` 54b780b..HEAD; `internal/landingshed/handback.go:49`.

Tool calls:
1. grep for docs, stencils and rule files naming halt kinds or unjudged lines, plus `prebuiltRetention` and `TrackedFileLockPath` references: the context lacked the repo-wide set of enumerating sites.
2. Read of the other verify sites' comments and the prune test table: the context lacked those files.
3. Read of the verify sites' doc comments and their `Unjudged()` handling: the context lacked whether they reach the new flag.

I created no throwaway repositories.
