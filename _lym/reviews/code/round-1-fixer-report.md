---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed change would render `- language: none` for the template, whose scoper is `none` and which declares no tier; the value stays `none` when the scoper is empty or `none` and no tier is declared."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

- F1: the red-first worktree build holds one gate slot, or runs inside an inherited one.
  The site is `gate red-first build`, the `-p` value comes from the pool's limits, and the build is listed among the non-tier holders in `internal/gateslot/doc.go`.
- F2: the build's environment is `gateEnv` with the hub env module, then the build's own env, wrapped in `gateslot.HolderEnv`.
- F4: the build is bounded by `withTimeoutMin`; a cancelled call, a failed scope, an unstarted shell, a timeout and a failed build each have their own refusal.
- F5: a run with unmatched test cases and a non-zero exit says it "ran none of them"; "before any test ran" is kept for a JUnit file with no test case.
- F6: a hub with a language scoper and no tiers renders the language line.
  Read for the unverified fact: `gateTiersOrNone` replaces only an empty value, and no stencil branches on `none`.
- F7: the Long help scopes the "counts as failing" sentence.
- F8: the docs, `internal/gatecli/doc.go` and the Long help name the refusal for an undeclared build.

Red-checks:

- `TestConfig_TierUse/TiersValue` (tier0), new dotnet row with no tiers: failed with `"none"` when the early return ignored the scoper.
- `TestTypeScriptRedFirstCallRun_.../ARunWhoseTestCasesNameNoChangedFileNamesVitestsRoot` (tier1): failed with "exited 1 before any test ran" when the old wording was restored.

Gates after the last edit: tier0 on `internal/gateslot`, `internal/gatecli`, `internal/configreg`, `internal/websterengine`, `internal/loomengine` and `contracts/stencils`, and tier1 `RedFirst` on `internal/gatecli`, all passed.

No test drives the build's slot hold, environment or timeout refusal, since those findings are no coverage gaps.

## Self-check

- fix-consistency, MEDIUM, `GateKey` on a non-tier holder: fixed.
- fix-consistency, LOW, stale "none when no tier" comments: fixed.
- fix-code-correctness, MEDIUM, timeout refusal reused another verb's line: fixed.
- fix-code-correctness, LOW, scope-start refusal labelled `gate test`: fixed.
- fix-code-correctness, LOW, `KeepLimits` did not cover the direct limits read: fixed.
- fix-affected-set, LOW, stale "none when no tier" comments (duplicate): fixed.
- fix-affected-set, LOW, exit-1 lists omit the undeclared build: fixed.
- fix-proposal, MEDIUM, timeout refusal (duplicate): fixed.
- fix-proposal, LOW, scope-start refusal label (duplicate): fixed.

The fix-consistency lens also noted, outside its scope, that a hub with tiers and `scoper: none` renders `- language: none`.
This round left that as it was.

## Disputed

## Deferred

## Rulings
