```yaml
lens: code-affected-set
outcome: reported
```

Task: work the code-affected-set lens over the diff's changes and list each change's affected set, covered or not.

**Per change, the set found:**

1. **`pushedGate` now returns `(string, error)`.** Its only caller is `run` at `tools/deploy/main.go:51`, which takes the result as `commit`. Covered.
2. **`writeRelease(source, …)` replaces `writeRelease(root, …)`.** Its only caller is `tools/deploy/main.go:138`, which passes `source`. No test calls it. Covered.
3. **New `releaseSource` and `readReleaseSource`.** The callers are `main.go:72` and `releasesource_test.go:56`. Covered.
4. **`signRelease` splits its stamp refusal.** The missing-stamp branch keeps the `-buildvcs=false` way forward, and the `LymWithNoStamp` row at `release_test.go:42` asserts it. The wrong-stamp branch now says "way forward: deploy again", and the `LymStampedWithAnotherCommit` row asserts it. The rows that sign successfully used to leave both `commit` and `builtRevision` empty. The new empty-stamp check would refuse them, so commit 3ceb9adf gave each row `c0ffee`. A grep for the old wording ("not with the commit", "being released") finds no other reader in Go, md or yaml outside `tools/deploy`. The other `buildvcs=false` hits (`internal/buildvcs`, `internal/testkit/lymbin`, `cmd/testtiming`, `docs/benchmarks/test-redundancy.md`) use or name the flag, not this refusal. Covered.
5. **The release is read before the build, a change in behaviour.** `tools/deploy/doc.go` was updated in the same diff. `docs/gate-farm.md:329-334` and `docs/overview.md:1420-1423` describe the gate-then-sign order and the outcome when the gate fails. Neither says which commit gets signed or when it is read, and both stay true. Covered, no edit forced.
6. **New git-spawning test `releasesource_test.go`.**
   - PATTERN-test-isolation requires `gitkit.HermeticGitEnv()` in `TestMain` (`pattern/PATTERN-test-isolation.md:7`), and commit 5ea07dd3 adds it to `testmain_test.go`.
   - PATTERN-test-speed says tier0 spawns nothing (`pattern/PATTERN-test-speed.md:138-151`). The test spawns git, so it calls `tiergate.Require(t, 1)`, in its own file apart from the tier0 `release_test.go`.
   - Covered.
7. **Commit messages.**
   - The `Root-Cause:` trailer of 105e0773 names the defect the diff removes: `writeRelease` read the commit and plugin after the build and gate, which the diff moves to `readReleaseSource`.
   - The accounts of 3ceb9adf and 5ea07dd3 match their diffs: the stamped rows and the hermetic env.
   - No `Pattern-Departure:` or `Loosened-Check:` trailer is present.
   - The `LymStampedWithAnotherCommit` row changes the substring it expects, not its strictness, so no check was loosened.
   - Covered.
8. **Declared PATTERN changes and stencils.** None are declared and the diff touches no stencil. Nothing to check.

**Findings:** none.

No throwaway repository was created.

Tool calls:
1. Searched for callers of `pushedGate`, `writeRelease`, `readReleaseSource` and `signRelease`, readers of the refusal wording in the docs, and release lines in `docs/overview.md` and `docs/gate-farm.md`. My context held none of these.
2. Read the hermetic-env rule in `pattern/PATTERN-test-isolation.md` and the `gitkit.HermeticGitEnv` definition. This was to check the testmain change, which no background in my context covered.
3. Read the test-only git rules in `pattern/PATTERN-gitrepo-client-boundary.md`, `pattern/PATTERN-test-isolation.md` and `pattern/PATTERN-test-speed.md`. This was to place the new git-spawning test's tier; my context lacked that background.
4. Searched the docs for passages describing the production deploy's release. The first grep's pattern missed them.
5. Read `docs/gate-farm.md:326-340` and `docs/overview.md:1418-1428`, to judge whether those passages still hold.
6. Searched the whole repo for the old refusal wording, to rule out readers outside `tools/deploy`.
