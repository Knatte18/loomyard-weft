```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing gate, Finalize and config paths that write or read the state D1–D6 introduce.

**Findings**

1. **BLOCKING — D4, D3: Finalize's failed-test rerun can wipe out a budget failure as "flaky."**
   - `internal/landingshed/verifygate.go` `rerunTestFailure` runs on every failed Finalize, landing or pr-review verify.
   - It parses the log with `gateslot.TierRunFailures` and `gateslot.FailedTests`, and reruns the named tests alone.
   - D4's finding prints test names (the five slowest). If those parsers read them as failed tests, the rerun runs only those tests. They pass, `onFlakyPass` records the budget failure as flaky, and the landing goes ahead.
   - If the parsers don't read them, the whole verify reruns, which is a third measurement D3 doesn't account for.
   - The record should say how a budget finding is printed so these parsers never see it as a failing test, and that a verify rerun does not clear it.

2. **MEDIUM — D4: "never a cold fixer" only covers the card gate.**
   - The fixers are reached from several places:
     - Finalize and landing go from `verifyGate.check` to a fixer unless the result is `Unjudged`.
     - darn-write, code-burler-fix and harden-burler-fix use their verify fixers.
     - Webster-Burler-Fix uses `webster-fix`.
     - `detachfixer.go` and `cardfixer.go` are the gate's own fixers.
   - A budget-only failure is neither unjudged nor a crash, so every one of these paths treats it as an ordinary failure and spawns a fixer.
   - The acceptance criterion tests only the card fixer. D4 needs to name how every fixer path recognises a budget-only failure, for example through a record field that the verify `Result` exposes the way it exposes `Unjudged`, or else narrow its claim.

3. **MEDIUM — D3: `--copies` and concurrent runs inflate the measurements.**
   - `lym gate test --copies N` (the harden-live gate) runs copies of a tier at the same time by design.
   - Both of D3's measurements are taken under that load, so a touched package fails on load the run chose.
   - The record doesn't say whether copies calls are exempt from the check or measured.

4. **MEDIUM — D6: a reconcile can remove the seeded keys before the rebuild.**
   - `internal/configengine/config.go` `warnUnknownKeys`: the warning names the reconcile that removes unknown keys.
   - If an old-binary `lym config reconcile --apply` or a hubreconcile pass runs between the seed and the rebuild, it deletes `package_budget_exempt`. The check then goes live with no exemptions.
   - D6 should require the seed to go in after the rebuild, or re-checked right after it.

5. **LOW — D3: two different rerun rules sit side by side.**
   - The gate already reruns a tier once in three cases (`internal/gatecli/doc.go`: "Bound: one rerun per tier run").
   - D3's re-run is a second kind of rerun inside the same call. The record should say that the gatecli doc's one-rerun bound is amended, and that a tier rerun (for a crash or shortage) followed by a budget re-run is still bounded.

6. **LOW — D2, D5: a carried green record skips the check.**
   - A carried or exact-tree reused pass (`internal/gatecli/doc.go` carry rules, and Finalize's exact-tree reuse) runs no packages, so it produces no measurement.
   - That's harmless for failing, since the tree is the one already judged. But a pass recorded before the check went live is reused without a budget check, and an `all`-scope call that is carried never issues D5's droppable notice.

**Paths traced**

- D1 config keys:
  - gateslot load and validation: survives.
  - Machine and local layers refusing Guard keys: survives.
  - Unknown-key warning and reconcile: breaks D6 (finding 4).
- D2 measurement:
  - `observePackage` elapsed: survives.
  - test_cache near-zero elapsed: survives (the record handles it).
  - Farm counter caller-side: survives.
  - Carry and reuse: partly skips the check (finding 6).
- D3 re-run and touched set:
  - gatecli's three-case rerun: coexists, but the bound isn't amended (finding 5).
  - `--copies`: breaks (finding 3).
  - Finalize `rerunTestFailure`: breaks (finding 1).
- D4 finding:
  - card fixer: survives, given the stated test.
  - Finalize and landing fixers, verify fixers, detach fixer: break (finding 2).
  - `RunRecord` tolerant write: survives.
- D5 notice:
  - `lym gate report` reading RunLogDir records: survives.
  - Carried `all` calls: no notice (finding 6).
- D6 seed:
  - Old binary warns: survives.
  - Reconcile: breaks (finding 4).

**Tool calls**

- Read `internal/configengine/config.go` around the unknown-keys warning, to see what an old binary does with the seeded key (my context had only a grep hit).
- Grepped gatecli for its rerun and carry rules, which my context lacked.
- Read the rerun and carry passages of `internal/gatecli/doc.go`, to trace the gate's own rerun and carry paths.
- Grepped `verifytree/failure.go` and the landingshed and loomshed rerun sites, to find who reruns failed gates.
- Read `landingshed/verifygate.go` `checkResult` and `rerunTestFailure`, the Finalize path that reads the gate failures.
