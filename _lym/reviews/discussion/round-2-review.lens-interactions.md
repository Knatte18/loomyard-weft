```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked pairs of decisions over shared state and then checked each criterion against the decisions it touches.

**Pairs checked**
- D2 × D3 (a moved rule's counted returns and `allOutputFilesExist` sites): held. `expiredTurnEnd` keeps its one file-contract call, and `handleGatedBoundary` keeps its one `[Errorf]` return and its `finalize(OutcomeDone)` returns. `switchAtLoadLimit` and `switchAccountAtLimit` have no audited marker return.
- D2 gate transitions × D3's rule that the new function returns no error: held. `evaluateGate`'s contract errors are built with `gateEntryError` (errors.New) from a decision value, and `evaluateGate` is not audited.
- D2 sandbox mapping × D5 codexengine sandbox exec rows: held. Exec keeps the missing-executable and signalled cases, and only the mapping becomes `tier0` rows.
- D2 × Constraints `PATTERN-file-length` and the D2 Review ratchet bullet: held.
- D2 × Constraints `PATTERN-test-only-code` × D6's export-for-test deletion: held.
- D3 × D6's kept enforcement tests × the D3 acceptance (file unedited): held.
- **D4 × D6 and the Goal (every rule stays tested), with the D4 Review bullet: broken.** See F1.
- D4 × D5 root flows over the rig: held for the capability sets that are present, and broken for the absent ones (F1).
- D5 tier1 tables × D7 measurement × the D5 process-count criterion: held. Hook, status-line and env-file commands go through `execkit` before and after. The plugin-hook rows stay uncounted both times. The `runSandboxProbe` exec stays uncounted both times, which the general "counts the processes the tests start through `execkit`" line covers.
- D7 `--no-carry` whole-package call × the cost ratchet: held. A call with package targets and no filter or copies has `ratchetPolicy.on` set and records `PackageCosts` (ratchet.go:81, :233). `latest` takes the newest record per package and tier (report.go:328-333).
- D7 × the Constraints snapshot (`tier2` baselines, `TestMain` included) × the D1 acceptance (top-level test counts): held. Both count in the same direction.
- D7 tier1 figures × Constraints "no package's cost baseline is raised": held. Tier1 is judged against the covering `tier2` baseline as an upper bound (ratchet.go:94).
- D5 corpus (no case added) × D6 recording reads × the D4 Review "no corpus case is added": held.
- D6 deletion of lower-package re-checks × D6 kept guard-coverage check × the D5 codexengine guard-kind rows: held.
- D6 kept test names (`TestTentAccount` and the others) × the D5 flows and the Open risks overlap with `tent-policy-agent-cache`: held.
- D8 × D6 removals: held.

**Findings**

**F1. MEDIUM, design, `_lym/discussion/decision-record.md:108-113` (D4 root-package bullet), with the D4 Review bullet at :255.**

- **Summary:** The D4 rig cannot reach the branches where a capability is absent, which contradicts D6 and the Goal that every rule stays tested.
  - D4 says every capability wrapper embeds `fakeEngine`, and that a plain `fakeEngine` holds no opt-in capability except `ForkAuditor`.
  - That is false. `fakeEngine` also implements `SetupScreenGuide` (`SetupWayForward`) and `InterruptGuard` (`RunningTurn`, `InterruptSettle`).
  - Any type that embeds `fakeEngine` therefore always holds these three capabilities, so no rig type can take the branch where one is missing:
    - the refusal to finish a fork-authorized done run whose engine has no fork audit (wait.go:2067);
    - `guardedInterrupt`'s refusal when the engine has no running-turn reading (interruptguard.go:34-36);
    - `notStartedError` without a way forward (startupsetup.go:57).
  - Today those branches are reached by wrappers that embed the `Engine` interface, such as `auditHidden struct{ Engine }` declared inside wait_test.go and `backgroundWakeEngine struct{ Engine }` in hold_test.go. D4 does not admit such a type, and the D4 Review bullet bans any outside the rig files.
  - D6 keeps every rule tested, and the fork-audit refusal guards a done run's finalize. So D4 as written silently drops rules that D6 and the Goal keep.
- **Fix:** In D4, correct the plain fake's capabilities to `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`. Then let the rig also hold capability-hiding wrappers that embed the `Engine` interface, one per absent capability the tests need, alongside the wrappers that embed `fakeEngine`.
- **Evidence:**
  - fakes_test.go:450 (`SetupWayForward`), :460 and :462 (`RunningTurn`, `InterruptSettle`), :504 and :511 (`AuditForks`, `AuditForksIncremental`)
  - engine.go:176-179 (`SetupScreenGuide`), :602-608 (`InterruptGuard`), :243 (`ForkAuditor`)
  - wait_test.go:1326 (`auditHidden struct{ Engine }`), hold_test.go:61 (`backgroundWakeEngine struct{ Engine }`)
  - interruptguard.go:34-36, startupsetup.go:57, wait.go:2067

**Tool calls:** none. My context already held every definition I needed. I created no throwaway repository.
