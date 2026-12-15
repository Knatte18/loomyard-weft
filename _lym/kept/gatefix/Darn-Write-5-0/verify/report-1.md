The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/arras-drop-parent-align/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/cardverify.TestRunner/a_raw_line_runs_inside_the_tenter_Confine_returns,_and_a_Confine_error_fails_it_unrun:
internal/cardverify/runner_test.go:97: RunLine(confined) = "exited 126"; want a pass

github.com/Knatte18/loomyard/internal/loomengine.TestLoadTapestryConfig/malformed_gate_fixer_spec:
internal/loomengine/arras_test.go:361: LoadTapestryConfig() error = "config key \"loom.gate_fixer\": modelspec: bracket part in \"opus[effort\" must end with ']' and have nothing after it; set a model-spec with \"lym config arras\", or \"\" to turn the guard pass off"; want it to contain "arras....

github.com/Knatte18/loomyard/internal/loomengine.TestLoadTapestryConfig/the_template_loads_and_WithTapestry_applies_every_plan_value:
internal/loomengine/arras_test.go:138: LoadTapestryConfig() = {Plan:{Model:opus[effort=high] TimeoutMin:7 Lenses: GateFixer:sonnet[medium] ReviewerModel:[sonnet[low]] FixerModel:[sonnet[high]] ReviewerFan:[full] FixerFan:[fix-plan] AssistReviewerModel:[] AssistReviewerFan:[] Judge:opus[low] Seed...
ignCap:8} GateFixer:}

github.com/Knatte18/loomyard/internal/landingshed.TestFixerTable/Table:
internal/landingshed/fixer_test.go:87: prompt does not contain input value "merged456"

github.com/Knatte18/loomyard/internal/loomrecipe.TestWebsterRoundCarriesNoGateKey:
internal/loomrecipe/gatequiescence_test.go:219: row "Weave" (engine "Implementer"): config["gates"] = [map[attempts:3 name:drift] map[attempts:1 fixer:arras.gate_fixer guards:darn-guards name:guards]]; want exactly the drift entry with 3 attempts -- a turn end whose Stop payload reports an outst...

github.com/Knatte18/loomyard/internal/loomrecipe.TestResume_DiscussionWriteRespawnsRatherThanReportDoneOffFileExistence:
internal/loomrecipe/resume_test.go:386: Run() error = shedadapters: Describe (seats): seat run: loomshed: clean gate: verifytree: git status in /srv/lf/raa9/tmp/lym-1001/r546s/TestResume_DiscussionWriteRespawnsRatherThanReportDoneOffFileExi282810107/001: git status --porcelain -z: exit 128: fata...

github.com/Knatte18/loomyard/internal/loomrecipe.TestResume_LiveMatchingRunAttachesInsteadOfRespawning:
internal/loomrecipe/resume_test.go:448: Run() error = shedadapters: Describe (seats): seat run: loomshed: clean gate: verifytree: git status in /srv/lf/raa9/tmp/lym-1001/r546s/TestResume_LiveMatchingRunAttachesInsteadOfRespawning4098852141/001: git status --porcelain -z: exit 128: fatal: not a g...

More failures are in the full log.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
