The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/run-machinery-core/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/battencli.TestWire_EverySeamFilled:
internal/battencli/wire_seams_test.go:347: intentionallyNil lists c.env.Pawl.Autonomous but wire() now fills it; remove the entry

github.com/Knatte18/loomyard/internal/shedarbiter.TestToldGeometryInvariant_AllowlistOnly:
internal/shedarbiter/seam_enforcement_test.go:50: internal/shedarbiter: stale import allowlist entry "github.com/Knatte18/loomyard/internal/dobbyengine" is imported by no production file; remove it
internal/shedarbiter/seam_enforcement_test.go:50: internal/shedarbiter: stale import allowlist entry "github.com/Knatte18/loomyard/internal/stopclass" is imported by no production file; remove it

github.com/Knatte18/loomyard/internal/loomcli.TestWire_DefaultConfig/bouncer_slug_and_segment_bounces:
internal/loomcli/wiring_test.go:631: loomrecipe.New(wired env) = loomrecipe: shedbuild: producer 2 "Discussion-Bouncer": shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/loomcli.TestNewShed_WrapsTheRowsNotifyParentOnNames:
internal/loomcli/rownotice_test.go:192: newShed() with no notify_parent_on = loomrecipe: shedbuild: producer 2 "Discussion-Bouncer": shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestEveryEntry_RejectsUnknownConfigKey/Bouncer:
internal/shedrecipe/conformance_test.go:128: Bouncer() with its minimal config = <nil>, shedrecipe: config key "blocking_escalates" is required; want a producer

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_HappyPath:
internal/shedrecipe/entries_bouncer_test.go:73: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_RunDirectory/CreatedBeforeAnyCall:
internal/shedrecipe/entries_bouncer_test.go:109: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_RunDirectory/DifferentSubdirsResolveToDifferentDirs:
internal/shedrecipe/entries_bouncer_test.go:130: bouncerEntry(a) error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_RunDirectory/EscapingFails:
internal/shedrecipe/entries_bouncer_test.go:158: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "run_subdir"

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ArtifactPathsResolveUnderAnchorPath:
internal/shedrecipe/entries_bouncer_test.go:177: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ReportNamePinning:
internal/shedrecipe/entries_bouncer_test.go:212: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_EnvJudgeFallback/SeedSpawnTakesTheRowsSeedTriple:
internal/shedrecipe/entries_bouncer_test.go:299: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_EnvJudgeFallback/JudgeSpawnTakesTheRowsJudgeTriple:
internal/shedrecipe/entries_bouncer_test.go:299: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_EnvJudgeFallback/SeedSpawnLeadsItsRoleWithTheRolePrefix:
internal/shedrecipe/entries_bouncer_test.go:299: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_EnvJudgeFallback/JudgeSpawnLeadsItsRoleWithTheRolePrefix:
internal/shedrecipe/entries_bouncer_test.go:299: bouncerEntry() error = shedrecipe: config key "blocking_escalates" is required; want nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ReportNameKeyRejected:
internal/shedrecipe/entries_bouncer_test.go:320: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "report_name"

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/EmptySegment:
internal/shedrecipe/entries_bouncer_test.go:339: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "Bouncer"

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/SegmentWithNoEntry:
internal/shedrecipe/entries_bouncer_test.go:339: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "Bouncer"

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/ReferenceWithNoDot:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/ReferenceWithEmptyModule:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/ReferenceWithEmptyKey:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/ReferenceNotAString:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "reviewer_fan_setting"

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/NamedSettingWithNilLookup:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/UnknownReference:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/FanValueNotAFanOrList:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/FanListHoldingANonString:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/AutoAcceptNotABool:
internal/shedrecipe/entries_bouncer_test.go:373: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "row \"review-bounce\""

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/EmptyReferenceNeedsNoLookup:
internal/shedrecipe/entries_bouncer_test.go:396: bouncerEntry() = (<nil>, shedrecipe: config key "blocking_escalates" is required); want a producer and nil

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/RetiredKey_model:
internal/shedrecipe/entries_bouncer_test.go:406: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "model"

github.com/Knatte18/loomyard/internal/shedrecipe.TestBouncerEntry_ConstructionFailures/RetiredKey_effort:
internal/shedrecipe/entries_bouncer_test.go:406: error = "shedrecipe: config key \"blocking_escalates\" is required"; want it to mention "effort"

More failures are in the full log.

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
