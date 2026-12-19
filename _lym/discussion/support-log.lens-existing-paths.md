```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced what the record's changes meet in code that already runs: guards, allowlists, PATTERN backgrounds, reports and cost records.

**Findings**

1. **MEDIUM — Scope / D6 / Out: "A new PATTERN entry".** PATTERN background files name tests the cut will delete or fold, and the record's scope does not cover editing those files.
   - Evidence:
     - `pattern/PATTERN-tent-exits.md` says the rule is "Held by" `TestAlertTenterBudgets` in `internal/dobbyengine/tenterbudget_test.go`.
     - `pattern/PATTERN-bolt-squash.md:19` names `TestSquashBoardDaily` in `internal/dobbyengine`.
     - `pattern/PATTERN-owner-machine.md:99` names `TestCatchUp` and `TestRun_CatchUp`, in dobbyengine's `catchup_test.go` and `loop_catchup_test.go`.
     - `pattern/PATTERN-run-fsm.md:40` and `:82` name `TestNewCommitStatusSeam` and `TestSettleCodeTip` in `internal/battencli`.
     - `pattern/PATTERN-pair-remote.md:205` names a createflow subtest by its full path.
   - D6 deletes or folds tests of exactly these kinds: the four commit-status seam tests overlap, and the createflow wrong-worktree refusal moves to one flow under D5.
   - Scope "In" lists only the three packages' comments and the research preamble, so these backgrounds go stale with no card to fix them.
   - The model commit `42172d7c2` edited two patterns for the same reason.
   - Fix: add background test citations to Scope "In". A renamed or folded holder gets its background line updated, which edits no PATTERN entry.

2. **MEDIUM — D2 acceptance against D7 and D4.**
   - "No other `_test.go` file of the package declares a harness or fake type" collides with the kept guard `TestBattenDriverDeps`. It builds on `newFakeReceiver`, which `run_test.go` declares (`internal/battencli/driverdeps_test.go:40`). D6 deletes most of `run_test.go`, and the guard stays "unchanged" under D7.
   - D2 names `flowrig_integration_test.go` as battencli's only rig, so this standing tier0 fake has to move into a tier1 hub rig file. The record does not say so.
   - Separately, dobbyengine's relay flow is an external test package: its `export_test.go` wraps `passHarness` as `OperatorHalt`, and `knockoff_relay_test.go` declares `quietCreel`. Neither can live in an internal `rig_test.go`.
   - Fix:
     - Name `newFakeReceiver` as a fake that survives and say where it lives.
     - Allow `export_test.go` as the rig's export to the external package.
     - Say where `quietCreel` goes.

3. **LOW — D10 against D4.**
   - After D4, `internal/dobbyengine` holds no tier1 test. `lym gate test` starts no binary for a tier a package has no test of, so no tier1 cost line exists for the after figure.
   - The record should say the after figure for dobbyengine is "no tier1 tests", not a count read from `package_costs`.

4. **LOW — D10, where the before and after figures come from.**
   - The 5462 is the `latest` field of a machine-wide report. Another task's gate runs on the same hub overwrite it.
   - The record does not tie "a gate run of this change" to a slug, for example by reading `lym gate report --slug test-cut-dobby-batten`. Without that, the after figure may be another run's.

5. **LOW — D6, and the record overall.**
   - `docs/benchmarks/test-redundancy.md` lists many tests the cut deletes, among them the `TestInnerRun_*`, `TestNotice_*`, `TestSeedChild_*` and `TestPreGoto` tests and `TestNewCommitStatusSeam`.
   - The record says nothing about leaving those rows stale or regenerating them with `-pkg`.
   - `PATTERN-test-speed` says a `-pkg` run rewrites only its own packages' sections, so a regeneration is cheap and merges cleanly with the peers.

**Paths traced, per decision**

- **D1** (pure functions called by production):
  - The test-only-code guard survives, because production calls each function.
  - The file-length ratchet survives, because extraction only shrinks the listed files.
- **D2:** breaks for battencli's kept guard and dobbyengine's external relay test (finding 2).
- **D3:** the tier-purity scan survives; the flows spawn nothing.
- **D4:**
  - `impactset.FileTier` and the tier-purity scan survive. `stencilkit.SeedInto` is a kit, barred from `os/exec`.
  - The `seamchild` child served by `testmain_test.go` survives.
- **D5:**
  - The flow rig's templates survive.
  - The PATTERN-pair-remote citation of the createflow subtest breaks (finding 1).
- **D6:**
  - The PATTERN background citations break (finding 1).
  - The rows in `test-redundancy.md` go stale (finding 5).
  - The `orchcli` and `reportcli` tests named `TestRefuseNonPrime` are separate tests in their own packages and are unaffected.
- **D7:**
  - `TestNoBareGoStatement` survives; `internal/shedverbs` holds its own copy.
  - `TestBattenDriverDeps` depends on a fake D8 would delete (finding 2).
- **D8:** the research-preamble guard survives. The status stays `acted-on`, and the outcome must not open with a status word.
- **D9:**
  - The loop's injected wait fields survive.
  - The real `lock` probe stays tested in the `lock` package.
- **D10:** the cost-line source breaks for dobbyengine (finding 3), and the figures are not tied to this run (finding 4).

**Tool calls beyond the inherited context**

1. Grepped for the three packages' test-file paths cited outside them: the context held no outside citations.
2. Looped every test name of the three packages over pattern, docs, `cmd/lym`, internal and contracts: to find name-only citations.
3. Ran the same loop past the first page and checked the gate config: the first output was cut short.
4. Read the guards' helper use, the PATTERN citation lines and the files that declare the cited tests: to confirm what the guards depend on and who owns each cited test.
