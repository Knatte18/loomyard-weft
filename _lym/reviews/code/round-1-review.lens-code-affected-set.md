```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each change in the diff, the callers, tests, docs and rules it affects, and whether the diff keeps each one correct.

**Per change: the set found, covered or not**

1. **`verifyGate.check` removed in favour of `checkResult`.**
   - Callers in `finalize.go`, `parentalign.go` and `fixerrun.go` are updated (covered).
   - Tests in `verifygate_test.go`, `verifygate_integration_test.go` and `finalize_gate_test.go` are updated (covered).
   - The header of `verifygate_test.go` is updated (covered).
   - No caller is left: the only remaining `.check(ctx` in `internal/battenshed/innerrun.go:792` is a different method.
2. **`failedGateLog` and `haltSpent`'s record read replaced by `spentGateOf`.**
   - Callers in `finalize.go`, `finalize_batch.go` and `parentalign.go` are covered.
   - The `failureLog` field has no reader left (covered).
3. **New spent-halt text from `causeAndWayForward`.**
   - The fixerrun tests' `wantReason` rows still match (covered).
   - No stencil or spec quotes the old text, per a grep of `contracts`, `plugins` and `pattern` (covered).
4. **`recordFailure` now removes the earlier record whenever it writes none.**
   - `verifytree/doc.go` and `landingshed/doc.go` are updated (covered).
   - The doc of the `FailureRecordPath` field in `internal/landingshed/fixer.go:53` and the Finalize doc at `internal/landingshed/finalize.go:1304` now read imprecisely (not covered, LOW).
   - The stencil at `contracts/stencils/landing/landing-template-fixer.md:27` says "when this line names one" and stays correct (covered).
   - `verifytree.pruneLogs` keeps only the log the record names. A halt's log whose record was not written is unprotected, but the halt ends the call, so this is no finding.
5. **`LandDeps` gains `LandedOnOrigin` and `PushLanded`.**
   - Wired in `battencli/land.go` and faked in `land_test.go` (covered).
   - The other constructors (`internal/shedrecipe/fixture_test.go:409`, `internal/testkit/envkit/envkit.go:757`, `internal/battencli/run_test.go:145`) leave both nil. They configure no deploy, so the nil seams are never called (covered).
6. **Land's deploy now waits for origin and retries once.**
   - `battenshed/doc.go` is updated (covered).
   - `docs/overview.md:1915-1920` still describes Land as pull, clean-prime wait, deploy and prune, with no push wait, deploy retry or new halt (not covered).
7. **`Fabric.HeadOnOrigin` added.** It spells `"refs/remotes/"+originRemoteName+"/"` instead of the package's named constant `originRefPrefix`, so it breaks `PATTERN-code-conventions` (not covered).
8. **Declared PATTERN changes:** the directive declares none, so nothing is owed.
9. **Commit messages:**
   - Each `Root-Cause` trailer names the defect its diff removes.
   - There are no `Pattern-Departure` or `Loosened-Check` trailers, and the one finalize fixture change is not a loosened check.

**Findings**

- **BLOCKING, design.** `internal/fabricengine/warpforward.go:43`: `HeadOnOrigin` builds the tracking ref from a repeated `"refs/remotes/"` literal instead of the package's named constant `originRefPrefix`. That constant is defined at `internal/fabricengine/replay.go:227` and used in `originreads.go:25,60,180` and `originreconcile.go:225,257`. `PATTERN-code-conventions` says "Writing a name or path that can go stale: one named constant … never a repeated literal" (`pattern/PATTERN-code-conventions.md`, Named constants). Fix: `f.code.IsAncestor(head, originRefPrefix+branch)`.
- **LOW, consistency.** `docs/overview.md:1915-1920`: the overview's account of the `Land` row omits the new behaviour. It does not say that Land asks the landing pusher to push and waits up to 10 min for origin's branch to hold the landed tip before the deploy. Nor does it cover the halt when the bound is spent, or the single retry of a deploy that failed while origin lacked the tip. The row's doc in `internal/battenshed/doc.go` was updated, so the overview is now the stale description of the same behaviour.
- **LOW, consistency.** `internal/landingshed/fixer.go:53` and `internal/landingshed/finalize.go:1304`:
  - `FailureRecordPath` is documented as "empty before any gate has failed". It is now also empty after a failed verify whose record could not be written, since `recordFailure` removes the earlier one.
  - The Finalize doc says "a failing one writes it", but a failing verify that writes no record now removes the one left before.
  - Evidence is the new `recordFailure` at `internal/landingshed/verifygate.go:92-100`.

Tool calls:
1. Grepped for remaining callers of `check`, `failedGateLog` and `failureLog`, and for docs, stencils and patterns that quote the changed texts. The manifest held definitions, not a search of `contracts`, `pattern` and `docs`.
2. Read the matching lines in the stencil, `PATTERN-gate-slot.md` and `docs/overview.md`, plus `fixer.go:50-56` and `finalize.go:1300-1308`. Only the file names had come back.
3. Read the `Land` row description in `docs/overview.md`, which the manifest lacked.

I created no throwaway repository.
