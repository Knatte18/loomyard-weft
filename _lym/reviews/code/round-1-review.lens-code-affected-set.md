```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what the diff's behaviour change forces outside the lines it touches. I found one finding.

**Per change, the set I found:**

- **`gateChainCommit` takes a passing or skipped probe as the gate's pass and runs no whole gate** (`internal/landingshed/finalize_batch.go:679-682`).
  - The only caller passing a probe is `bisectBatch` (`finalize_batch.go:524-526`). It feeds the result into `judgeBatchGate`, where `reason == ""` gives `batchGatePassed`. Covered.
  - `leadBatch` passes `testsProbe{}` (`finalize_batch.go:473`), so it is unaffected. Covered.
  - `TestGateChainCommit_ProbeDecidesWhetherTheWholeGateRuns` (`finalize_batch_test.go:223-251`) was updated. Covered.
  - `TestFailedTestsProbe_RunsOnlyNamedGoTests` (`verifygate_test.go:592`) is unaffected, since probe construction did not change. Covered.
  - `pattern/PATTERN-landing.md:46` still says "Each prefix first runs the chain's failed tests alone, and runs its whole gate only when they pass." **Not covered; this is the finding below.**
  - `pattern/PATTERN-gate-slot.md:134` describes `gateslot`'s next-arrival probe, not this path. Unaffected.
- **The `repeatsFailure` contract** (`verifygate.go:458-465`): a pass or skip reports false. That is unchanged, and the caller now branches on `probed.Status`. Covered.
- **`failedTestsProbe` doc** (`verifygate.go:437-441`): updated in the diff and consistent with the new branch. Covered.
- **Package doc `internal/landingshed/doc.go:108-112`**: updated in the diff. Covered.
- **The new log line** "the chain's failed tests pass at this commit…" (`finalize_batch.go:680`): no test, doc or stencil asserts landingshed log text with this phrase. Covered.
- **Repository-wide search** for the old rule's wording outside `docs/research`, `.lym`, `_lym` and `.scratch`: the only stale hit is `pattern/PATTERN-landing.md:46`.
- **Declared PATTERN changes**: the directive declares none, so nothing is due.
- **Commit trailers**:
  - `Root-Cause:` on 7cffb0f names the fall-through in `gateChainCommit`, which the diff changes. It holds.
  - `Loosened-Check:` on bd416df names the removed row `ProbePassesWholeFails`. The behaviour that row pinned is inverted on purpose, and the reworked `ProbePasses` row (whole gate failing, never called) asserts the new contract. That is no loosening of a surviving behaviour, so the trailer holds.
  - No `Pattern-Departure:` trailer is present. That bears on the finding below.

**Findings:**

1. **BLOCKING, class `consistency`, location `pattern/PATTERN-landing.md:46`.**
   - The `PATTERN-landing` background still states the old Bisection rule. Each prefix "runs its whole gate only when they pass", but the diff now runs no whole gate when the probe passes.
   - The diff neither updates the background nor carries a `Pattern-Departure:` trailer explaining the departure.
   - Evidence: `pattern/PATTERN-landing.md:45-46` against the new branch at `internal/landingshed/finalize_batch.go:679-682` and `internal/landingshed/doc.go:110-111`.
   - Fix: update line 46 to match the new rule, saying that a prefix where the failed tests fail again fails and one where they pass passes, both without its whole gate.

Tool calls:
1. grep for probe callers, tests and docs across `internal/landingshed`, `pattern/` and docs. The manifest named no tests or docs beyond the one test.
2. grep in `pattern/PATTERN-landing.md` and `pattern/PATTERN-gate-slot.md`, plus reads of `verifygate_test.go:585-640` and the bisection test list. I needed the pattern backgrounds' wording and the probe tests outside the manifest.
3. Read `PATTERN-landing.md:40-50` and grep for other flow tests using `FailedTestsCall`, `bisectBatch` and `leadBatch`. This confirmed the stale line's context and checked for other tests asserting the whole gate after a probe pass.
4. Repo-wide grep for the old rule's wording in md, go and yaml files. This checked for any other doc or stencil stating it.

I created no throwaway repository.
