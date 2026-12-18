---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/battencli/beamfork_integration_test.go:145
    summary: MemberResumedOverACompletePairWhileItsBeamHoldsLosesThePair passes only after the preceding subtest has made armed's pair, and run alone it fails on a hold count that does not name the missing pair
    fix: "At the top of the MemberResumedOverACompletePairWhileItsBeamHoldsLosesThePair closure, before wireForHub, add a precondition check using the package's pathExists helper (lifecycle_integration_test.go:238, package battencli): `if !pathExists(fabricengine.WorktreePath(h.Location, \"armed\")) { t.Fatalf(\"precondition: armed has no complete pair; the subtest that arms it from the beam makes it and must run first\") }`. This adds a guard and moves no assertion."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/beamfork_integration_test.go:198
    summary: The comment above TaskOfAGroupingProjectForksFromThePrime says every other create test makes a prime-forked pair, but every other create in this test forks from the beam or is refused
    fix: "Replace the comment at beamfork_integration_test.go:198 with: `// Other create tests in this package make and assert a pair forked from the prime, so this step reads the fork parent alone.`"
  - id: F3
    severity: NIT
    class: consistency
    origin: handler
    location: internal/battencli/lifecycle_integration_test.go:671
    summary: The FourRowRun doc comment rests its coverage claim on another step of the file, which breaks the self-contained comment rule
    fix: "Replace lines 671-672 of lifecycle_integration_test.go with: `// The task's recipe is darn. No row after Seed-Child reads the recipe, so one run of the whole list covers those rows for every recipe a child may run.`"
---

### [LOW] Resumed-member subtest depends on the subtest before it

**Location:** `internal/battencli/beamfork_integration_test.go:145`

**Issue:** The subtest reuses the complete `armed` pair that `RunArmedFromTheBeamForksTheMemberFromItWhileThePrimeIsDirty` makes.
Run alone under `-run`, or after the first subtest fails before its create, there is no pair to reuse.
The create then takes the `Add` path (`wire.go:1122`) and the removal hold (`wire.go:1138`), giving 2/2 against the wanted 1/1.
The failure message names the hold count, not the missing precondition.
The function comment at line 80 states the reuse only in general terms.

### [LOW] Grouping-project comment states a false premise for this test

**Location:** `internal/battencli/beamfork_integration_test.go:198`

**Issue:** The comment reads "A pair forked from the prime is made by every other create test".
Inside `TestWorktreeCreate_ForksFromTheBeam`, `armed`, `inner` and `late` fork from `b`, and `left` and `orphan` are refused, so no create here makes a prime-forked pair.
The premise holds package-wide, where the change description puts it (`_lym/landing/summary.md:14`).
For example, `stepSeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords` asserts `origin.ParentWorktree` is the prime (`lifecycle_integration_test.go:543`).

### [NIT] FourRowRun doc comment leans on another step

**Location:** `internal/battencli/lifecycle_integration_test.go:671`

**Issue:** The clause "the Seed-Child flow step seeds a tapestry task" justifies this test through another test, so its doc comment is not self-contained.
The claim that no row after Seed-Child reads the recipe holds:
- Run-Shed's spawn is recipe-agnostic (`wire.go:1476`).
- `landDeps` in `land.go` reads no recipe.
- The child's finalize row is the constant `finalizeRow` (`battenshed/innerrun_owner.go:16`).

## Focus settlements

- Assertion inventory. Every check of the removed steps is still made by the merged SeedChild step:
  - the seed recipe, `params.parent`, the child-recipe record, the parent worktree and bootstrap agreement;
  - the absence of the other slug's run directory;
  - ResolveStatus's lock directory, and ReadStatus's nil error and found=false;
  - the local layer, the resolved `max_bounces` and the config-change diff;
  - the outcomes of both rows, which are now stricter, since producer and Done are checked for both.

  The closed-key step keeps every assertion it had.
  The only weakened check is the one the `Loosened-Check:` trailer names, and its cause is a measured figure (587 code git processes over six creates).
- Real status read after Seed-Child and the child's `WriteSeed`. `WriteSeed` creates only `RunDir` under `_lym`, while `StatusLock` sits under `ScratchDir` in `.lym` (`shedrun/paths.go:268`), so nothing before ResolveStatus creates the lock directory and that check can still fail.
  The status file stays absent because neither Seed-Child nor `WriteSeed` writes `status.json`.
  A leak of prime's committed status for the slug would make found true, so each assertion can still fail for its defect.
- Shared hub state. The closed-key step that follows runs over prime's committed records, but it asserts only on its own slug and on `SelfRunID` in its own pair.
  The rewrap step runs on its own task hub. No later step is affected.
- Beam test ordering. The prime is dirtied before the first subtest and never restored. `Add` with a named parent refuses no prime dirt (code-correctness lens, `fabricengine/add.go:364`).
  No later subtest forks from the prime. The `-run` dependence is F1.
- `beamForkParent` for `grouped` covers the fork-parent decision, and the prime-forked create path is asserted package-wide. The comment's wording is F2.
- Census text. Both copies agree with each other, the commit message and the summary.
  The units are code git processes for the three flows and all git processes for the package total, the same units as the board entry.
  The before figures come from tree 9c7c8085e, as the record's parent decision asks.
  The fall is attributed with the caveat that the package total holds other changes.
  The census file holds 8,476 start events, 3,159 of them fixture-marked. A read-only attribution by repository path puts the three flows at or below the claimed code counts, with 201 code processes unattributed.
  The census ran after the fold commit, and only docs changed after it.
- Stale references. The removed names survive only in `docs/research` measurement reports, which the prose rule exempts.
  The rewritten file header and function comments match the code, apart from F2 and F3.

## Rejected

- Doc comment length of `stepSeedChild_SeedsTheChildFromItsOwnEntryOverPrimesBattenRecords` (16 lines). It lists the behaviours the merged step asserts, each needed to judge what the step covers, so it is not implementation narrative.
