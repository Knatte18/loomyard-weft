```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F2, F3 and F1's `EpisodeSet` core).

**1. BLOCKING: `internal/beamcli/dobbynoticestamp_integration_test.go`, `TestHubDobbyDeps_RunListingPostsARefusedAutonomy` (F2's proposal, commit e6385823e)**

The test now passes with the original defect in place, so nothing pins that listing a run posts its refusal.

- Take the `Runs` seam without the `autonomy.level(run.Slug)` loop. Both `deps.Runs()` calls post nothing.
- `deps.RunWatch.Post` then calls `autonomy.stamp`, which calls `level` and then `tellRefusal`. The refusal posts synchronously before the watch line.
- The creel log is therefore `[{DOBBY, refusalPrefix}, {DOBBY, "the run halted; autonomy: false"}]`, which is exactly the new `want`.
- The only `postedMails` assertion runs after the watch post, so it cannot tell whether the listing or the stamp posted the refusal.
- The test's doc comment ("pins that listing a run reports its refused beam.autonomy") is now false. So is the line in `_lym/landing/summary.md` under Tests, "It fails before the fix, since the listing posted nothing."

Change: keep both listings, then assert `postedMails` equals `[{DOBBY, refusalPrefix}]` before `RunWatch.Post`. After the post, assert the two-mail list. The first assertion pins the listing read, and the second pins the shared episode. I derived this from the code and did not run it.

**F1 and F3:** no findings.

No further tool calls.
