```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens over F1, F2 and F3.

**Findings:** no findings.

**F1 (set: sites that claim the cap holds or compaction fires at the cap).**
- The rerun search covered every non-test Go file and the Markdown files under `internal` and `docs`.
- Sites that still describe Claude or the generic contract are correct: `spec.go:77-79`, `piecer.go:47` and `:210`, `dobbyengine/doc.go:252`, `docs/overview.md:2195-2196` and `claudeengine.go:168-169`.
- The Codex-specific sites are updated: `codexengine.go:36`, `:155`, `:297` and `docs/overview.md:731-733`.
- `codexengine/command.go:65-66` and `:96` call `autoCompactTokens` "the context size at which Codex compacts the session". That stays true of the launch-line field, so I found no stale site.
- No test covers the 9/10 arithmetic in `Prepare`. `command_test.go:35-36` builds `launchLine` directly with 90000. Under the rubric this is not a finding: the review said the row needs no change, and a wrong share cannot corrupt state.

**F2 (set: shuttle-section launch options).** `docs/overview.md:731-733` is the only shuttle-section site. The piecer paragraph at `:2195-2196` already says "at a limit below the cap", so the two agree.

**F3 (set: tests of `ContextCap` and `autoCompactWindow`).**
- Beyond the merged test in `settings_test.go`, the only other tests are `spec_test.go:105-107` (negative cap refused) and `piecer_test.go:153` (`ContextCap` is 100000).
- Neither belongs in the fold. No other test asserts `autoCompactWindow`.
- No leftover reference to the deleted `TestPrepare_ContextCapReachesSettings` remains in any `_test.go` file.

**Unchecked:** none.

**Throwaway repositories created:** none.

**Tool calls (2 of 6):**
1. `grep -rn` over non-test Go and Markdown in `internal` and `docs` for cap and compaction terms. My context lacked any sweep for sites outside those the review named.
2. `grep -rn` over `_test.go` files for `ContextCap` and `autoCompact`. My context lacked the full set of tests touching the cap.
