The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/review-branch-own-session/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/cmd/lym.TestCLIForm_EveryCommand:
cmd/lym/clitree_test.go:415: lym board upsert: Long is 2058 bytes; the cap is 2000, so move the long page into the package doc
cmd/lym/clitree_test.go:415: lym review: Use token "<branch|pull" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span; Use token "request" is not <arg>, [<arg>], <arg>..., [<arg>...], --flag <value> or a {...} span; Use token "number>" is not <arg>, [<arg>], <arg>..., [<a...

github.com/Knatte18/loomyard/internal/battencli.TestWire_EverySeamFilled:
internal/battencli/wire_seams_test.go:342: c.env.Sampler.SubjectGone is nil after wire(); fill it or list it in intentionallyNil with a reason

github.com/Knatte18/loomyard/internal/loomcli.TestWire_EverySeamFilled:
internal/loomcli/wiring_seams_test.go:249: c.env.Sampler.SubjectGone is nil after wire(); fill it or list it in intentionallyNil with a reason

github.com/Knatte18/loomyard/internal/fabricengine.TestAdd_WiresAPairAndRollsBackAFailedOne/MakesThePairOverANamedOriginBranch:


github.com/Knatte18/loomyard/internal/pattern.TestOverview_RealFilePassesCheck:
internal/pattern/overview_test.go:36: long-line PATTERN-pair-remote (line 35): entry rule text is 288 characters, over the 280 cap

github.com/Knatte18/loomyard/internal/pairteardown.TestRemovalsOfAReviewPair/ALandedRunsTeardown:
internal/pairteardown/leftover_integration_test.go:245: git update-ref refs/heads/landed-weft refs/heads/main-weft in /tmp/lym-1000/r6myh/TestRemovalsOfAReviewPair3294968502/001/bares/weft-bare: exit 128; output: fatal: refs/heads/main-weft: not a valid SHA1

github.com/Knatte18/loomyard/internal/pairteardown.TestRemovalsOfAReviewPair/ACancelsTeardown:
internal/pairteardown/leftover_integration_test.go:245: git update-ref refs/heads/cancelled-weft refs/heads/main-weft in /tmp/lym-1000/r6myh/TestRemovalsOfAReviewPair3294968502/001/bares/weft-bare: exit 128; output: fatal: refs/heads/main-weft: not a valid SHA1

github.com/Knatte18/loomyard/internal/pairteardown.TestRemovalsOfAReviewPair/AnOrphansRemoval:
internal/pairteardown/leftover_integration_test.go:245: git update-ref refs/heads/orphaned-weft refs/heads/main-weft in /tmp/lym-1000/r6myh/TestRemovalsOfAReviewPair3294968502/001/bares/weft-bare: exit 128; output: fatal: refs/heads/main-weft: not a valid SHA1

github.com/Knatte18/loomyard/internal/testkit/envkit.TestFullEnv_FillsEverySeam:
internal/testkit/envkit/envkit_test.go:71: NilSeams(FullEnv) = [Sampler.SubjectGone]; want none

github.com/Knatte18/loomyard/internal/testkit/envkit.TestNilSeams_ReportsExactPaths:
internal/testkit/envkit/envkit_test.go:168: NilSeams = [CommitPlan Landing.OpenFabric Sampler.SubjectGone SeedChild.WriteSeed Shuttle Teardown.Remove]; want [CommitPlan Landing.OpenFabric SeedChild.WriteSeed Shuttle Teardown.Remove]

github.com/Knatte18/loomyard/internal/testkit/envkit.TestNilSeams_SkipsNilLegalPaths:
internal/testkit/envkit/envkit_test.go:221: NilSeams = [Sampler.SubjectGone]; want none for nil-legal seams

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
