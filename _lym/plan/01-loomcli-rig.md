# Card 1 — loomcli-rig

**Create:**
- `.scratch/test-cut-loom-plan-ledger.md`

**Edit:**
- `internal/loomcli#`
- `docs/research/no-fake-other-modules/loom-landing.md`

**Intent:** Open the cut by measuring the six packages before any change (D6), then fold `internal/loomcli`'s test rig into one support set (D3).

Measure first, before the first edit to any of the six packages:
run `lym gate test --wait --tier 1 --no-carry ./internal/loomcli ./internal/planparser ./internal/planglyph ./internal/loomrecipe ./internal/loomengine ./internal/burlerengine` in the foreground,
then `lym gate report --slug test-cut-loom-plan`, and take each package's `package_costs` entry whose `latest.measured` and `latest.host` match that call;
a package holding `tier1` tests counts only with a non-zero `latest.processes`.
When one shows zero, run the same call once more and read the report again; when it still shows zero, the ledger names the package as unmeasured, and card 33 reports it to the parent.
Write the ledger `.scratch/test-cut-loom-plan-ledger.md`, a transient draft card 33 hands to the parent for the change description:
per package its test lines (`wc -l` over its `*_test.go`), its top-level test functions other than `TestMain` (`grep -c '^func Test'` minus `TestMain`),
and its `tier1` git calls and processes, or "no `tier1` test" for `planparser`, `loomrecipe` and `loomengine`.
Below the figures the ledger holds one section per package, where every later card that removes a test appends one line per removed test:
the row or flow now holding its rule, or the reason it holds none (a wording pin, a lower package's own answer, or a past finding with no kept break).

Then the rig, test files only; no production file of the package changes.
`internal/loomcli/hubfixture_helper_test.go` stays the hub rig.
The local receiver and fake builders of the decision, halt, card, raddle, resume and driver-arm tests move into one new support file, `internal/loomcli/receivers_helper_test.go`, `untagged`, holding one builder per job:
- one decision receiver for `newDecisionFake`, `newDarnDecisionFake` and `newReplaceFake`;
- one card-verb receiver for `newCardVerbFixture`, `partsFixture` and the inline receiver at `renumber_test.go:323`;
- one resume and driver-arm receiver for `newResumeVerbReceiver`, `newResumeTestReceiver`, `newTestLLMArmReceiver`, `newTestSpawnAndWaitReceiver`, `newResumeBranchReceiver` and the inline receivers of `gotoresume_test.go` and `arm_seed_test.go`;
- one `SendDriver` fake for `fakeDriverSender` and `eventSender`, and one pane-probe fake for `fakeDriverPaneProbeForArm` and `fakeDriverPaneProbeFull`;
- `haltFixture`, `raddleVerbFixture` and `decisionFake` move as they are.
The overlapping writers fold into one each: one self-run status writer for `writeRunStatus`, `awaitHub.writeStatus`, `writeStatusFixture`, `writeStatusFile`, `writeTestRunState`, `writeTestRunStateAt` and `writeTestRunStateRaw`;
one seeded-status writer for `seedAndCommitStatus` and `haltFixture.seedStatus`;
one loom config writer for `seedLoomConfig` and the three `seedLoomConfigWith*` variants;
and one board config writer, `writeConfigFile`, for `seedDarnHubConfig`, `writeHubGateConfig`, `writeSamplerConfig` and `seedHardenerConfig`.
Every caller moves to the kept helper in the same commit; a folded helper is deleted.
The rig adds no new kind of stand-in, and no fixture builder call site, so `TestLoomcliTests_StayWithinTheBuilderCallCap` still passes.
No test is removed, so the ledger's `loomcli` section stays empty here.
The `## loomcli` rows of `docs/research/no-fake-other-modules/loom-landing.md` that name a moved helper's file, such as `decisionFake` and `raddleTestBoard`, name the support file; their verdicts and the preamble stay (D8).
The card widens no `tier0` test; it adds 0 seconds to one `tier0` run.

**ImpactSummary:** Test-only reshuffle of loomcli's helpers into one support file; every loomcli test file that calls a folded helper changes its call, no production code and no other package changes.
