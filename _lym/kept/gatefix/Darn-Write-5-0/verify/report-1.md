The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/review-branch-ow-followup-9b92b1/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/beamcli.TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders:
internal/beamcli/dobbyleftover_integration_test.go:72: seed the board entry of halted-review: task "halted-review" has origin_branch and recipe "", and a review runs the sampler recipe: set the recipe to sampler, or drop origin_branch

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
