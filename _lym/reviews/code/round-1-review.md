---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-tests
    location: internal/loomcli/smoke_prebootstrap_integration_test.go#TestLoomFailedReedUpRefuses
    summary: The fold leaves the stamp check after a refused loom start unable to fail, since the resume subtest stamps the hub first, so nothing pins that start reconciles the hub config before reed Up, and no Loosened-Check trailer names it
    fix: "In TestLoomFailedReedUpRefuses, inside the \"go driver\" subtest's \"start refuses and spawns nothing\" subtest (after the step subtest, which may itself reconcile), remove the stamp with os.Remove(hubStampPath(loc)), fail with t.Fatalf when that errors, then call requireStartRefusal(t). A missing stamp counts as stale (internal/hubreconcile/walk.go readCurrentStamp: found && BuildKey == key), so start must reconcile again, and requireStartRefusal's stamp check at its end then proves that start wrote it before reed Up. Keep the comment above that check, which then holds again. In _lym/landing/summary.md, change \"without dropping an assertion\" so it stays true after the fix, for example \"keeping every assertion able to fail\". Unverified: that the test fails once start's reconcile is removed; check by running the test with the reconcile call skipped."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/smoke_prebootstrap_integration_test.go#TestLoomFailedReedUpRefuses
    summary: The llm-driver start now runs on a pair whose status file the go-driver start committed, so it takes the re-entry path and passes the owner and act-rule checks first, and requireStartRefusal accepts any ok:false refusal, so a refusal from an earlier check would pass a test named for reed Up
    fix: "In requireStartRefusal, after the ok:false check, assert that the output names the reed config's invalid value, for example strings.Contains(out, \"not-a-mouse-value\"), with a t.Errorf naming the output. Unverified: the exact text reed's config load prints for the bad mouse value; read it from a run of the test, or from reedengine's config validation, before choosing the substring."
---

### [BLOCKING] A refused start's stamp check can no longer fail after the fold

**Location:** `internal/loomcli/smoke_prebootstrap_integration_test.go`, `requireStartRefusal` inside `TestLoomFailedReedUpRefuses`.

**Issue:** Before `81d2d5843`, each start case ran on its own freshly copied bad-reed pair, which had no build stamp.
The check at the end of `requireStartRefusal` ("The start gate reconciles the hub's config before reed comes up, so the stamp exists although the verb refused") then proved that `loom start` reconciled the hub before reed Up refused it.
After the fold, the `resume reconciles the hub config before arming` subtest writes the stamp and asserts it with `t.Fatalf` before any start case runs.
So the three start cases see a stamp whether start reconciles or not.
No other test asserts the stamp after `loom start`: every other `hubStampPath` check is on resume, including `smoke_resumearming_test.go`.
The assertion is kept as text but loosened in effect, and no commit in the range carries a `Loosened-Check:` trailer.
The commit message ("Each case keeps its assertions") and the change description ("without dropping an assertion") claim that coverage survives, but it does not.
The code-tests, code-correctness and code-affected-set lenses each found this independently.

### [LOW] The llm-driver start refusal is not tied to reed Up

**Location:** `internal/loomcli/smoke_prebootstrap_integration_test.go`, `requireStartRefusal` and the `llm driver` subtest.

**Issue:** The go-driver start seeds and commits the pair's status file before it reaches reed Up (`sharedbootstrap.go` step 2).
`reseed` removes only the seed file, so the llm start finds `ErrSeedExists` and takes the re-entry path.
`refuseOwnedElsewhere` and `refuseByAct` now judge an existing status file (`ownercheck.go:129`).
`requireStartRefusal` checks only exit 1 and `"ok":false`, so the case no longer shows that the refusal comes from the bad reed config.
The test still checks that nothing is spawned.

## Rejected

- code-scope's LOW scope finding on the fixture template and the fold: the settled change touches `internal/loomcli`, and `PATTERN-test-speed` requires a package to run within the gate's time budget. Cutting the package's fixture time is therefore work the traced change forces, and the change description says why.
- code-affected-set's A1: the same defect as F1, merged into it.
- code-tests' finding 2: the same defect as F2, merged into it.

## Notes on the focus entries

- Merge `02f7784d0`: its remerge diff settles only the parent's lowered ratchet values in `cmd/lym/filelength_test.go`, and the settled side's entries are unaffected. No finding.
- Go-literal exemptions: the amendment changes no production code apart from adding one row, `CommentLintExtensions`, to batten's `intentionallyNil` test table. It opens no new `go.mod` or Go-extras read on a non-Go row. No finding beyond the carried-over records the decision record lists.
- Change description: the new section's claim "without dropping an assertion" is covered by F1. The exemptions section and the Merge danger lines are unchanged since the settle, so this amendment round leaves them to the settled review.
