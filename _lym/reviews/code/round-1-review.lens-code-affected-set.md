```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I checked everything that calls, reads, asserts or documents it.

**Per change, the affected set and whether it is covered**

1. **`pushOwnerCommit` returns nil for a claim whose push a held lock still defers, and starts `SpawnSync`.** This is a behaviour change: the old `ErrClaimPushRefused` path for that case is gone.
   - The only `Claim:` caller is `internal/battencli/owner.go:229` (`claimBoardEntry`). It wraps the error and reads `Lost`, and it relies on nothing being on origin. Covered.
   - `internal/shedtransient/shedtransient.go:45` still maps `ErrClaimPushRefused` to `TransientBoardClaim`, which is right for the moved-ref case that remains. Covered.
   - `shedtransient_test.go:49,63` wraps the sentinel directly, so it is unaffected. Covered.
   - The sheddriver rows (`driverules.go:310-312,381`, `driverules_test.go:103-105`, `lymsettle_test.go:77,171`) and the `shedverbs/loop_test.go:1027` and `battencli/driverdeps_test.go:92` rows are keyed on the class, not the cause. Covered.
   - `internal/stopclass/stopclass.go:13`: the `ClassBoardClaim` doc says "a start failing on a held board lock among them". That cause can no longer produce this class. **Not covered**, see the finding below.
   - Stencils: `contracts/stencils/friction/friction-template-reflection.md:52`, `internal/loomcli/doc.go:20` and `internal/loomengine/anomaly.go:36` name "board-claim" without naming a cause. Covered.
   - In `ownerset_integration_test.go`, the row at 373 and `Refusal_ClaimRejectedOverAMovedRef` at 604-622 still pin the moved-ref refusal, and the deferral rows were updated. Covered.
   - Docs: `docs/research/stop-classes-remeasure.md:78` and `docs/research/weft-main-push-race.md:36,85` are dated measurement reports. They are exempt and claim nothing current. Covered.

2. **Doc comments of `ErrClaimPushRefused`, `SetOwners` and `pushOwnerCommit`, and the package doc's concurrency section** (`boardengine/doc.go:447`). They match the new code paths at `ownerset.go:416-417` and `430-437`. Covered.

3. **`shedengine.TransientBoardClaim` doc** (`transient.go:29`). It matches. Its sibling `stopclass.ClassBoardClaim` was left unchanged (finding below).

4. **Rubric checks.**
   - Repository rules: `PATTERN-child-processes` holds, since the spawn is logged in `spawnSync` (`spawn.go:55`). `PATTERN-owner-machine` holds, since the claim follows the owner check in `writeOwners`. `PATTERN-refusal-way-forward` holds, since the non-claim refusal still names `lym board sync` (`ownerset.go:437`).
   - Declared PATTERN changes: none are declared, so nothing is raised.
   - Commit messages and departures: `1bd591dcf` carries a `Root-Cause:` trailer naming the defect the diff removes. There are no `Pattern-Departure:` trailers. Covered.
   - Stencil wording: the diff changes no stencil.

**Findings**

- severity: LOW
  class: consistency
  location: `internal/stopclass/stopclass.go:13`
  summary: The `ClassBoardClaim` doc still says the class includes "a start failing on a held board lock". After this diff, a claim whose push a held lock defers returns nil and never reaches `ErrClaimPushRefused` or `TransientBoardClaim`. The only cause left is origin refusing the push over a moved ref, which `shedengine/transient.go:29` now says.
  evidence: `internal/stopclass/stopclass.go:13`; `internal/boardengine/ownerset.go:430-437`; `internal/shedengine/transient.go:29`
  fix: Reword the doc to say a board claim push origin refused over a moved ref at Worktree-Create, and drop the held-lock clause.

**Tool calls**

1. One grep of `docs`, `contracts`, `pattern` and `PATTERN.md` for claim, lock, refused and deferred wording, plus reads of `stopclass.go:8-16` and `driverules.go:375-385`. My context had no search of the repository's docs and specs, and lacked the text around the stale `stopclass.go:13` line and the class mapping.

I created no throwaway repositories.
