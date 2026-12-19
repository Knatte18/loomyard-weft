```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths, tracing the existing code paths each decision meets.

**Paths traced, per decision**
- D2, moved rules in new files → `cmd/lym/filelength_test.go` ratchet entries (lowered or removed): survives.
- D2, new production files → `seam_enforcement_test.go` and `promptengine_enforcement_test.go`, the `//lym:guard` tests that scan the package: survives. A pure function names no provider and is called from production.
- D3, new files → `completionsignal_enforcement_test.go`'s `forEachScannedFunc` reads only the six listed files: survives as the record bounds it.
- D4, rig wrappers → production's type assertions on the engine: breaks (F-EP1). The paths are `interruptguard.go:34`, `interruptguard.go:70-72`, `startupsetup.go:57`, `wait.go:2067`, `crashresume.go:31/111`, `accountrelaunch.go:58/155`, `session.go:419`, `run.go:1373/1396` and `send.go:392`.
- D5 and D7, tier1 call over the four packages → `tierTestTargets` keeps packages holding a test of the tier or a tier it covers (`tierrun.go:948-951`). So `bashlookup`, which has only tier0 tests, still runs in tier1 and gets a cost row: survives.
- D7, `latest` per package and tier → every kept record of the slug writes it (`report.go:328-333`), card and batch calls included. Costs are recorded only while the ratchet is on (`ratchet.go:81-82`: no filter, no copies) and only for a package that did not fail (`ratchet.go:225`). "Read right after" a `--no-carry` whole-package call names its own record: survives. A failing package records no cost, which the record does not mention. That is out of my lens.
- D6, recordings → `internal/testkit/hostrunkit/hostrunkit.go:18` reads `claudeengine/testdata/corpus/master-fork-running/transcript.jsonl` for the fabricengine, creelcli and webstercli tests. D5 keeps the corpus replay and adds or removes no corpus case, so that file stays: survives.
- D8, text naming removed tests → `docs/research/no-fake-other-modules/shuttle-reed.md` names shuttle testdata, and D8 covers that file: survives. `docs/research/glyph/glyph-audit-2026-10-17/report.md` is a dated audit report, which D8 neither names nor needs to: survives.

**Findings**

**F-EP1**
- Severity: MEDIUM. Class: design. Location: `_lym/discussion/decision-record.md:99` (D4's root-package bullet), with the D4 Review bullet at `_lym/discussion/decision-record.md:241`.
- Summary: D4 says a plain `fakeEngine` holds no opt-in capability but `ForkAuditor`, and that every capability wrapper embeds `fakeEngine`. That is false, and it leaves the production branches for a missing capability unreachable from the rig as written.
- Evidence:
  - `fakeEngine` already holds `SetupScreenGuide` (`fakes_test.go:450` `SetupWayForward`; interface at `engine.go:176-179`) and `InterruptGuard` (`fakes_test.go:460`, `462`; interface at `engine.go:602-608`), besides `ForkAuditor` (`fakes_test.go:504`, `511`).
  - Production reads each capability's absence:
    - `interruptguard.go:34-36` refuses the interrupt when the engine has no `InterruptGuard`.
    - `startupsetup.go:57` leaves out the way forward when the engine is no `SetupScreenGuide`.
    - `wait.go:2067` refuses a fork-authorized done run whose engine has no fork audit, the `finalize [Errorf]` site that `completionsignal_enforcement_test.go:116-118` audits.
  - A wrapper that embeds `fakeEngine` inherits every method of `fakeEngine`, so it cannot hide any of these capabilities.
  - Today the absent branches are reached through types that embed the `Engine` interface: `wait_test.go:1326` `auditHidden struct{ Engine }`, `hold_test.go:61` `backgroundWakeEngine struct{ Engine }`, and `session_test.go:604`, `614`.
  - D4 does not provide for such hiding wrappers, and the D4 Review bullet bans declaring them outside the rig files.
- Fix: In D4, list what a plain `fakeEngine` really holds (`ForkAuditor`, `SetupScreenGuide`, `InterruptGuard`). Say that the rig also holds hiding wrappers that embed only the `Engine` interface, so each missing-capability branch stays reachable. Name those branches: `interruptguard.go:34`, `startupsetup.go:57` and `wait.go:2067`.

Tool calls:
1. Grep for readers of shuttle testdata outside the four packages, for guard markers, and for `bashlookup`'s tiers: the manifest held no reader outside the package and no tier selection.
2. Grep of `hostrunkit` and of the gate code for covered tiers: to confirm what the outside reader reads, and to find how a tier picks its packages.
3. Grep of `gatecli/tiers.go` for the tier's test targets: the manifest lacked the narrowing to packages that hold a test of the tier.
4. Grep for the narrowing function's definition: to locate it.
5. Read of `gatecli/tierrun.go:930-969` (`tierTestTargets`): to confirm that covered tiers count, so `bashlookup` runs in tier1.

I created no throwaway repository.
