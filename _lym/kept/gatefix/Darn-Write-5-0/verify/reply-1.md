Fixed: `TestGateTest_SingleTierRunsUnderItsEnvFlagsAndPrebuild/a_prebuilding_tier_whose_targeted_package's_tests_do_not_use_the_lym_binary_builds_nothing`.

The standalone worktree's `gate.yaml` set scoper `none`, a row that reads no tier tests, so the tier always built the binary.
That is the intended behaviour of the earlier commit that reads tier tests only under the go-packages scope kind.
The subtest now rewrites the worktree's gate config with scoper `go` before it runs, asserting the same thing.

`lym gate test --gate darn-write` passes (tier1 and tier0 guard), and `lym loom lint-comments` reports ok.
Nothing is left over, and the worktree is clean.
