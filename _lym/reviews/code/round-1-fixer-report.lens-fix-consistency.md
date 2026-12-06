```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1 and F2 change set. One finding:

**LOW — `_lym/landing/summary.md`, "What changed" bullets 1 and 4 (not edited this round) name test functions that no longer exist.**
- The strand-name bullet names `TestHubDobbyDeps_RunNoticePostCarriesTheRunsAutonomy` and `TestHubDobbyDeps_RunListingPostsARefusedAutonomy`. They are now subtests `RunNoticePostCarriesTheRunsAutonomy` and `RunListingPostsARefusedAutonomy` of `TestHubDobbyDeps_RunMailsCarryTheRunsAutonomy` (`dobbynoticestamp_integration_test.go:129,238`).
- The config-only bullet names `TestHubLandDeps_FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig`, now the subtest `FileTaskReleasesTheTaskAndCodeReviewCapsReadTheHubConfig` of `TestHubDobbyDeps_LandingSeamsOverOneRig`.
- The fixer added a new bullet naming the new parents but left these two bullets as written, so the summary now uses both names for the same tests. A name search for those functions finds nothing in the tree.
- Suggested fix: name the parent test, or the subtest path, in both bullets.

The other places I checked agree with the change set:
- Only the summary and the code have a stale-name risk. The `docs/research` hits for the old names are `calls.tsv` and `packages.tsv` measurement data, which record a past run and are exempt.
- The F1 outcome text is identical in `report.md` and `docs/research/README.md`, opens with `open;`, and keeps `status: open`.
- The F1 text matches the final diff (parallelised serial tests, shared rigs, no full rewrite) and names nothing of the tooling.
- The summary's "Every test keeps its assertions" holds. The second orch-mail subtest now compares only the mails after `postedBefore`, a narrowing to its own slice rather than a loosening, since the first subtest checks the earlier ones. No `Loosened-Check:` trailer was needed.

Tool calls (1):
1. `grep -rn` for the old test names across the tree. My context lacked a search for stale references outside the two edited test files.

No throwaway repositories created.
