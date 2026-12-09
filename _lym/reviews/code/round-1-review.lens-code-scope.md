```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the Goal's decisions, using only what my context already holds.

**Decisions.** The record is a decision record alone, with no `Added after Discussion` entries. Its board entry has two goal points under `## Goal` / `## Expected`:
- **G1:** no notice for the per-worktree keys that belong to the beam pair itself, such as `beam.pull_request` and `beam.window_placement`.
- **G2:** more generally, no notice for a key that is absent on both the base and the parent and that only the beam's own worktree set.

**Changes, each mapped to a decision:**
- **C1** (`internal/landingshed/finalize.go:953-956, 975-976`): adds `beamLanding` and skips any key whose Base and Parent are both `configengine.AbsentValue` on a beam landing, in every module. Traces to G1 and G2.
- **C2** (`internal/landingshed/finalize.go:922-934`): rewrites the `configChangeNotice` doc comment to state the new rule. Forced by C1, because the old comment no longer described the function. The comment is also tightened to shrink the file, which the ratchet forces (C4).
- **C3** (`internal/landingshed/finalize_test.go:932-939, 1005-1012`): adds the `beamOwnAdditions` row. Forced by C1, as its test.
- **C4** (`cmd/lym/filelength_test.go:43`): lowers the ratchet entry from 1712 to 1711. Forced by C1 and C2: PATTERN-file-length requires an entry to be lowered when its file shrinks. `wc -l` gives 1711.

**Decisions, each mapped to the changes that build it:**
- **G1:** built by C1. `beam.pull_request` and `beam.window_placement` are absent on base and parent, so they are skipped, and C3 asserts this.
- **G2:** built by C1. The diff reads "only the beam's own worktree set" as "a beam landing (`BeamRecord != nil`, wired only for `RecipePawl` at `internal/loomcli/landingdeps.go:94-95`) with Base and Parent both absent". A task landing is unchanged, which matches the "beam's own worktree" qualifier.

**Findings:** none. Every change traces to G1 or G2 or is forced by one that does, and both goal points are built. No change goes beyond the Goal: the any-module reach of C1 is G2's "more generally a key", which the Goal does not limit to `beam.yaml`.

**Tool calls:** none. My context already held the diff, the record, the board entry, the function and its wiring. I created no throwaway repository.
