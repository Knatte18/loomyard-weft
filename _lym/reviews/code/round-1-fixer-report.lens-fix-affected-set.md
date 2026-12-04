```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the searches behind the findings whose premise is a set and testing whether the fix covers every member.

**Findings left unchecked:** none of the set-type ones (F3, F4, F5, F6, F7) were skipped. I ran no separate search for F1 or F2, since each concerns a single test.

**Coverage**
- **F3:** other "once per call on the farm" sites are `docs/overview.md:1094`, `internal/gateslot/template.yaml:17` and `:54`, `pattern/PATTERN-gate-slot.md:26` and `internal/gatecli/farmroute.go:363`. They are short summaries, the review asked for the bound only in `doc.go` and `docs/dotnet-hub.md`, and the fix made none of them worse. No finding.
- **F4:** `keepBuild` is the only non-test site that moves a run's build entry into the store. Covered.
- **F5:** `runsession.go:145` is the only non-test caller of `layOut`, and `internal/farmserve/doc.go` states the new failure behaviour. Covered.
- **F6:** the farm and cache-bound statements in `docs/gate-farm.md`, `internal/farmserve/doc.go` and `trim.go` include kept builds. The `docs/research` mentions are dated records. Covered.
- **F7:** every protocol assertion and message in the search names 9. Covered.

**Findings**
- **LOW**, `internal/gatecli/doc.go`, the new `Bound:` lines under "# Build step": they were inserted between the build-env sentences and "A build that fails there fails that tier run…". "There" meant the farm, but it now follows "It ran under that run's own directory … names that run's path" and reads as that directory. Moving the `Bound:` lines below the paragraph's failure sentences, or writing "fails on the farm", fixes it.

**Tool calls** (6, no throwaway repositories created)
1. `git grep` for once-per-call wording: failed on the `:!_lym` pathspec. It was needed because the context did not show the repo-wide sites for F3.
2. `git grep` for farm-build and cache-bound wording: failed on the same pathspec. It was for the F6 sites not in context.
3. `git grep` for protocol numbers: the context showed only one line of the F7 set.
4. `git grep` for build-entry, `layOut` and `keep` sites: the context did not show every F4 and F5 caller after the change.
5. Reran call 1 without the exclude.
6. Reran call 2 without the exclude.
