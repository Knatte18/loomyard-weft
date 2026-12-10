# Gate fix reply

## Fixed

- `internal/configsync` `TestDecideHubBaseFile_SeedsFromHubPrimeOrTemplate`, both beam rows.
  The two rows asserted that seeding beam's default from the prime strips the per-task keys.
  Commit ae0b3dcb9 removed that strip (beam's `DefaultDenied`), as decision Q1 in the decision record directs, since the Bolt beam.yaml now holds those keys.
  The rows now assert the decided behavior: the prime's per-task keys (`autonomy: halts`, `pull_request: "off"`) carry into the seeded file.
  Commit 78327d05a; the test passes under the gate.

## Not mine: failures `lym gate test --gate darn-write` reports that report-1 does not list

My commit changes only test rows in `internal/configsync`, so it caused none of these:

- `internal/beamcli` `TestHubDobbyDeps_LandingSeamsOverOneRig/FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig` (dobbydeps_integration_test.go:853): CodeReviewCaps reads soft 1, hard 4; it wants 7 and 9.
- `internal/beamcli` `TestHubIntakeDeps_ReadsTheBoard` (dobbyintake_integration_test.go:49): the test sets the prime's autonomy through the worktree layer, which this change refuses.
- `internal/webstercli` `TestPersistentPreRunE_BatcherSelection/config_load_refusals_carry_config_invalid_only_for_broken_content` (verbs_test.go:1943): the way-forward text changed.
- `internal/loomcli` `TestWire_BatchProfileFaults/RetiredActiveKeyRefusesWireWithItsOwnWayForward` (wiring_test.go:211): the error now names the Bolt batcher.yaml path.
- `internal/loomcli` `TestPerchHardCap`, the plan-cap and code-cap rows (circling_test.go:724): the raise hint now includes `--layer default`.
- Guard `internal/lymcwd` `TestEnforcement_FabricVocabulary/tree-scan`: `internal/hubreconcile/primefold.go` has a bare weft/warp token outside the owner set.

The gate's tier1 skips the comment lint for this gate.
To lint comments, run `lym loom lint-comments --base c8d19684a7608fbe54d4da1cf8de879906062bb1`.
