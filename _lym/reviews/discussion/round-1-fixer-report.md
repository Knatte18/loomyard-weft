---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "decisionreplace_test.go is not dropped outright: it stays in D6's Files as a user of a moved function, for that use alone, since internal/loomcli/decisionreplace_test.go:469 calls recordReplacedValue, which the moved trailer rows also use (recordhistory_test.go:32). The false premises are removed as proposed."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed list of tier1 tests that call the cleanup is incomplete: newBadReedUpFixture (internal/loomcli/smoke_helpers_test.go:399) registers it for a tier1 test too. D2 says only some fixtures do, at tier1 and tier2, with one example. The copy helper is stated as proposed."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "startPusher is a seam field that wire sets (internal/loomcli/wiring.go:1437), not a loomCLI method, so D9 admits wiring members: methods and seam fields. The Bound names landingDeps, driftDeps and parentLockDeps instead of the landing, seam, drift and parent-lock deps: seamDeps is a test helper over landingDeps (readsfamily_landing_test.go:32), and lym loom goto reads through driftRecordsDeps (gotoresume.go:50)."
  - id: F9
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The wording also names the tier2 tests' copy calls, which A changes when every hubforge.Copy call moves to D2's copy helper, beside their registrations."
---

# Fixer report: discussion, round 1

## Changes

- **F1:** D3 drops the guard move from its text, Files line and criterion, and its rationale says why the guards stay. The support log's Rejected alternatives has the move. Scope, D11 and the aim 1 assumption name the exception.
- **F2:** E depends on A and D. D1 states the shared ratchet entries, and D5 and D6 list `cmd/lym/filelength_test.go`. D1's rationale and criterion, the order assumption and the support log agree.
- **F3:** D1 says a task's Files cover what its bar's pattern selects, with `fixtureprocesses_integration_linux_test.go` as the one exception, owned by A. D2 has a Files line, and D6 and D7 list the missing files.
- **F4, fixed differently:** D6 drops the path classification, `subjects.go` and the claim about steps that need a real commit. `recordhistory_test.go` is listed because its rows move with the trailer reading.
- **F5, fixed differently:** D2 has A add one copy helper that registers the cleanup, and its criterion says only that helper calls `hubforge.Copy*`.
- **F6:** Constraints say the cause is unknown and cite the code against the longer-run explanation. D2's rationale gives the missing cleanup as the reason.
- **F7:** D2 has the cleanup wait on a timer inside a select, citing costkit's doc.
- **F8, fixed differently:** D9's entries, Bound and criterion, and the matching assumption, admit the wiring members. The pusher deps are placed behind `lym loom pusher`.
- **F9:** D8 names `IsAncestor` as loomcli's own git-process read, the `CommitsNotIn` walks as fabricengine's, and the other reads as go-git. The aim 2 risk and the support log agree.
- **F12, fixed differently:** D7, its criterion and D10's rationale say F leaves the tier2 tests' steps unchanged.

No code or test changed, so no test needed a red check, and no gate was run.

## Self-check

Four forks ran, and each returned a report.

- fix-consistency 1, MEDIUM (D11's exception also covers the trailer reading D6 moves): fixed; the exception names goto guards only.
- fix-consistency 2, LOW (siblings do not mention the guard exception): fixed-differently; Scope and the aim 1 assumption name it. The `PATTERN-loom-core` line is unchanged, since the support log records it as at the length cap and D11's background file carries the exception.
- fix-consistency 3, LOW (D7 omits the tier2 copy calls): fixed.
- fix-consistency 4, LOW (D2's Files omit `builderbudget_test.go` and `export_test.go`): fixed.
- fix-consistency 5, LOW (the support log's claim about the wiring's seams is too broad): fixed.
- fix-consistency 6, LOW (the support log's Turn 1 names revision lookups): fixed.
- fix-consistency 7, LOW (`relevant.md` still says the guards move): deferred; see below.
- fix-claims 1, LOW (the list of tier1 cleanup users is incomplete): fixed.
- fix-claims 2, MEDIUM (the Bound is too broad for drift): fixed.
- fix-proposal 1, MEDIUM (D and F still meet at `aheadCheckGotoGuard`): fixed; D5 keeps that guard and `codeBranchHoldsOwnCommit` as they are.
- fix-proposal 2, LOW (`decisionreplace_test.go` calls the trailer writer): fixed, with the next finding.
- fix-way-forward 1, MEDIUM (D6's Files omit the users of moved functions and constants): fixed.

## Disputed

None.

## Deferred

No review finding is deferred.

- fix-consistency 7: `_lym/discussion/relevant.md` is outside this round's write surface. Its lines on `finalizeguard.go` and `settledguard.go` still call them refusals that move into loomcore. Whoever owns that file can close this by saying the guards stay in loomcli.

## Rulings

None.
