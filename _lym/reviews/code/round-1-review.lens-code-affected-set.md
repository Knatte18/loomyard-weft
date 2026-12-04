```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I checked what reads or describes it outside the touched lines.

## Per change: what reads or describes it, and whether it is covered

1. **`gateChainCommit` gains a `probe` argument** (`finalize_batch.go:408`).
   - Callers `leadBatch` (`:284`, passes `""`) and `bisectBatch` (`:328`) are both updated.
   - `internal/loomcli/finalize_queue_integration_test.go` reaches it only through `Call`. Its signature does not change. Covered.
2. **`bisectBatch` probes each prefix first.**
   - `doc.go:85-86` and `pattern/PATTERN-landing.md:32` are both updated.
   - `pattern/PATTERN-gate-slot.md:138-140` describes the chain gate's rerun and says nothing of the probe. Its batch bullet still holds, since the probe is a separate step and the landing pattern owns it. Covered.
   - Decision record entry "Bisection probes each prefix…": covered.
3. **`rerunTestFailure` drops the whole-verify fallback and its `command` argument.**
   - The one caller, `checkResult:389`, is updated.
   - Comments at `doc.go:132-137` and `verifygate.go:401-412` are updated.
   - `pattern/PATTERN-gate-slot.md:138-140` is **not** updated, and is now wrong. See F1.
   - `internal/verifytree/doc.go:24-26`, the "When that rerun was the whole command … RemovePass" passage, is generic, and websterengine and weaverengine still drop passes. It stays true. Covered.
   - `docs/research/rewrite/shrink-estimate-2026-11-18/landingshed-spec.md:89` is a dated research estimate, not a contract. No finding.
4. **`dropPass` field removed from `verifyGate`.**
   - Only `verifygate.go` and `verifygate_test.go` used it, and both are updated.
   - The websterengine and weaverengine `dropPass` fields are separate and untouched. Covered.
5. **New `failedTestsRun`, `failedTestsProbe`, `repeatsFailure`.** Each has callers only in the diff and in its tests. Covered.
6. **Log message text changed** ("its failed tests run once more…"). Searching code, tests, docs and stencils found no other reader of the old wording. Covered.
7. **Test fixtures moved from the .NET failure to a Go failure** (`finalize_gate_test.go`). The flaky-heading assertions in those tests are kept. Covered.
8. **Doc claim "the whole verify never runs twice on one head"** (`doc.go:135-136`, `verifygate.go:408-409`). It conflicts with `checkResult`'s gate-config-refused rerun, which runs the whole `command` again on the same head (`verifygate.go:382-386`), and with `doc.go:127`, which says so. See F2.
9. **Commit messages and departures.** The range carries no `Pattern-Departure:` trailer. No departure from PATTERN-landing or PATTERN-gate-slot is excused, and none is needed apart from F1's stale text.
10. **Declared PATTERN changes.** My directive declares none, so there is nothing to check.

## Findings

**F1. LOW, consistency, `pattern/PATTERN-gate-slot.md:138-140`.**
The gate-slot background still says any Finalize failure "whose report lists tier and guard runs alone reruns once on the same head". The diff narrows that rerun to failures whose tests can run alone. A failure naming a test that is not Go now takes no rerun and goes straight to the fixer.
- The background is a repository rule document describing this behaviour, and the diff leaves it stale.
- Fix: add that a failure whose tests cannot run alone, such as one that is not Go, takes no rerun.
- Evidence: `pattern/PATTERN-gate-slot.md:138-140` against `internal/landingshed/verifygate.go:426-430`.

**F2. LOW, consistency, `internal/landingshed/doc.go:135-136` and `internal/landingshed/verifygate.go:408-409`.**
The new comment says "the whole verify never runs twice on one head". `checkResult` still reruns the whole `command` on the same head when the first run's gate config was refused (`verifygate.go:382-386`), and the package doc says so four lines earlier at `doc.go:127-128`.
- Fix: limit the clause to the flaky rerun, for example "so a test failure never runs the whole verify twice on one head".
- Evidence: `doc.go:127,135-136`, `verifygate.go:382-386,408-409`.

## Tool calls
1. Grepped the repo's docs, code, specs and patterns for wording about the same-head or flaky rerun. My context had no list of prose describing the rerun.
2. Grepped docs, pattern files and the `_bolt` specs for "flaky" and "rerun" in the landing context, to find rule documents the manifest lacked.
3. Read `pattern/PATTERN-gate-slot.md:112-145` and the `docs/overview.md` rerun lines, which call 2 surfaced and the manifest lacked.
4. Read `internal/verifytree/doc.go:18-30` and the research spec row, to check whether the `RemovePass` prose depends on the removed landing path.
5. Grepped `contracts/stencils` for landing, rerun or bisection wording. No stencil was in my context, and the search found none.

I created no throwaway repository.
