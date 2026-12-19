```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points.

**Decisions** (the board entry's `## Expected`; the record has no `Added after Discussion` entries):
- **G1:** a deploy releases the commit it built, or the Land row passes when a later landing's deploy already covers its commit.
- **G2:** two landings' deploys never run over each other.

**Changes and what they trace to:**
- **C1, release read before the build** (`main.go` `run` and `pushedGate`; `release.go` `releaseSource`, `readReleaseSource`, `writeRelease`): G1.
- **C2, stamp refusal split in two** (`release.go:113-122`): forced by C1. A stamp naming another commit now means HEAD moved before the build.
- **C3, `doc.go` sentences** (`doc.go:18-20`): forced by C1, since the doc goes stale without them.
- **C4, `TestSignRelease` rows gain `commit`/`builtRevision`, and the expected refusal changes** (`release_test.go`): forced by C2, because a row with an empty stamp is now refused first.
- **C5, the new `releasesource_test.go` test**: G1, as its test.
- **C6, `gitkit.HermeticGitEnv()` in `TestMain`** (`testmain_test.go`): forced by C5. The new test spawns git, and PATTERN-test-isolation requires hermetic git.

**What builds each decision:**
- **G1:** C1, C2 and C5 build its first alternative. Nothing builds the second ("Land row passes when a later landing covers its commit"). The residual window is left to the first alternative, so it is only partly met; see F1.
- **G2:** no change builds it. Existing code already covers it within one hub. `LandLock` is one path per hub (`internal/shedrun/paths.go:630`, built from the prime location in `internal/battencli/land.go:58`). `landProducer.Call` holds it from `land.go:204` through the deploy at `land.go:265`. So two Land rows' deploys on one hub run one at a time. A manual `tools/deploy` run, or a landing on another hub that deploys to the same GOBIN, is not a landing's deploy on this hub. I don't count that as a gap in G2.

**Findings:**

F1
- Severity: MEDIUM. Class: scope.
- Location: `tools/deploy/release.go:118-122` (with `tools/deploy/main.go:51-72`).
- Summary: G1 is not met in the window the diff leaves open. HEAD can still move between `pushedGate` and the moment `go build` stamps lym. In that case the deploy refuses with "deploy again" and the Land row halts, although the next landing's deploy covers its commit. That is the halt the board entry reports, and neither alternative of G1 holds.
- Evidence: `internal/battenshed/land.go:340-365` re-runs a failed deploy only when origin lacked the landed tip. Any other non-zero exit returns `deploy failed: exit code …`, which `Call` turns into Stuck (`land.go:272-273`). The summary admits the window exists (`_lym/landing/summary.md:16-17`).

No unrequested-scope findings.

Tool calls:
1. `internal/shedrun/paths.go:620-640` and `internal/battencli/land.go:50-70`: to confirm the land lock is one path per hub and is wired into every Land row. My context had the call sites but not the path's derivation.

I created no throwaway repositories.
