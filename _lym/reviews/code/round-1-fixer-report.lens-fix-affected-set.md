```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each finding's set (fix-affected-set).

**Findings left unchecked:** none. I found no other site in `contracts/`, `docs/overview.md` or the package docs that still says a successful landing sends nothing. `internal/battenshed/doc.go:133` ("A clean landing posts no notice") speaks of batten's own notice only, so it still holds. No other site names the deleted `AHaltedLandingPostsItsLine` row in the files I saw.

**Findings:**

1. **LOW.** Changed text: `contracts/orchrole/orch-role.md`, `## After landing`, "A landing that succeeds sends at most one line about itself, which asks for nothing".
   - A motif run with `beam.land_notice` off and `beam.run_watch: stops` or `rows` sends two lines.
     - `watchRun` has no motif check and suppresses only when `watch.LandNotice` is true (`internal/dobbyengine/runwatch.go`), so the `landed` watch line goes out.
     - `rememberRuns` also owes the Sketch line whatever the setting reads (`internal/dobbyengine/landnotice.go`, `case run.Motif && run.Landed`).
   - The Sketch line does ask for something, as the motif bullet below the changed text says.
   - The sentence holds only if "A task run" in the line above excludes motif runs, and the text does not say so.
   - The same bound also fails in a narrower case: `beam.land_notice` was never read ahead of Land and reads on afterwards. `watch.LandNotice` stays nil, so both the watch line and the landing notice go out.

2. **LOW.** Changed text: the new `## After landing` wording, against `_lym/landing/summary.md` `## Design decisions`.
   - The summary still names only the `[run watch]` passage as the contract change.
   - It does not mention that `## After landing` now says which line a successful landing sends.

**Tool calls** (5):
- `git grep` with a bad pathspec, which failed: no content read.
- `git grep` for sites about landing lines and the run watch: my context held only two spans of the contract.
- `sed` of `battenshed/doc.go` and `grep` of `contracts/orchrole/*.md` for landing-line statements: the other role files and that doc span were not in context.
- `sed` of `dobbyengine/land.go` and `landnotice.go` `rememberRuns`: neither function body was in context.
- `grep` for formatted "landed" lines: needed to see which other lines a landing sends.

I changed and committed nothing.
