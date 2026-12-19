---
round: 2
focus:
  - "internal/fabriccli/cleanupremove_integration_test.go#TestCommand_CleanupRemoveScenario, origin-only sweep step: which keep rules in internal/fabricengine/cleanuporiginonly.go (another machine's run, a name the local board lacks, a name ending in a standing or foreign run's slug, a set-aside tag on a review-marked commit, an unmarked tag, no board file) does a test now assert, and would each assertion fail if its rule broke?"
  - "Same test, open-PR step: does a test outside internal/fabricengine/cleanupremotewarp.go now check that a never-merged branch stays on origin and a squash-merged one is deleted through the unlanded read and the merged-PR lookup that internal/fabriccli/cleanup.go passes in?"
  - "internal/fabriccli adoptremote, removelanding and anchor integration tests: for the no-origin fork of a weft branch on checkout and reconcile, the teardown of an owed landing with FABRIC_SKIP_PUSH set, and a child forked before its parent's anchor move and then merged into it, is each held by an assertion, here or lower down? Do restored steps leave process env or a removed origin behind for later steps?"
  - "_lym/landing/summary.md: compare its account of dropped assertions with the test diff, including the healthy clone's empty seam_warning; is each drop named, and is each named lower holder real? Does it report the outcome of the check for remaining remote get-url and config --list call sites after df347ad19 (internal/gitrepo/pushdestination.go, internal/gitexec), and match internal/pairteardown/teardown_test.go on the owed-landing refusal?"
  - "docs/research/test-git-call-sources.md and its docs/research/README.md entry: do the stated cause of the fall in git processes and the list of what stays open match the figures in the change description?"
  - "internal/fabriccli/cli_test.go (clone whose hub walk fails) and pushsyncstatus_integration_test.go (step using the locked pair): on a failure of an earlier check or step, is the second hub's teardown still registered, and do dependent steps stop?"
---

The entries name the sites where this round's changes are expected, so that fresh review checks both the restored coverage and the description of it.
