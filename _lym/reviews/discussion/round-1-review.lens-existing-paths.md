```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: tracing which existing code paths meet the state each decision introduces or changes.

**Paths traced, per decision**

- **D2, the template check.** `requireBoardAtUpstreamTip` (`template.go:246-256`) reads `refs/heads/&lt;branch&gt;` of `RecordsBare`. On a one-repository base, `CurrentBranch` of the board is `main` (`OneRepositoryBoardBranch`), and `refs/heads/main` of the one origin is the code tip. The unchanged check would fail every build. D2 names this and changes it. **Survives.**
- **D2, the copy's fold push.** `commitRelocatedBinding` (`template.go:479`) runs `push --force origin HEAD`. My scratch run (git 2.53.0) confirmed it lands on `refs/heads/main`, so the code branch. D2 names this too. A second scratch run confirmed that a fold sent to `refs/lym/heads/main` also updates `refs/remotes/origin/main` through the records store's fetch refspec, so the board reads clean against `@{u}`. **Survives.**
- **D2, reusing today's one-repository builder.** `NewOneRepoHub` → `CopyCodeBare` (`hub.go:190`) calls `tb.TempDir`, which `templateBuildTB` refuses (`template.go:362`). D2 copies the code bare into the template root and drives `cloneHub` directly, which avoids this. **Survives.**
- **D2, relocation and packing of a one-repository tree.** The refspecs and `lym.primeRecordsBranch` are text config, so `relocateHub` rewrites them. `gitDirsUnder` and `packRepositories` find both stores. **Survives.**
- **D2 and D3, `cloneHub`'s `Bolt.Push` and `forgetCloneCorrespondence` during a build.** Both run as they do for today's templates. **Survives.**
- **D3, catching up the first board in the build.** The first board is clean and behind the tip, so a fast-forward works. If that catch-up goes through `fabricengine.Bolt.Pull`, it first runs the registered Bolt replayers (`bolt.go:337-347`), which is process-global state `PATTERN-test-isolation` bars a build from reaching. **Held only for a plain git fast-forward; the record does not say which.**
- **D3, moving the second board on a copy.** **Breaks.** The fold amends the tip (`template.go:478`), so the pushed tip is a sibling of the second board's HEAD, not a descendant. Relocation has also left the second board's `.lym-warp` dirty in the working tree. `Bolt.Pull` returns a skip and does nothing on a Bolt that is dirty or diverged (`bolt.go:339-341`), and `pull --ff-only` fails on the divergence.
- **D3, the first board's push after the fold.** It has to stay the raw force push. `Bolt.Push` would meet a rejection on the diverged tip and replay (`bolt.go:154-157`). D3 says "pushes it as today". **Survives.**
- **D3, teardown and Hub rebasing.** `hubAt` rebases a single `primeCwd` and `hub` (`template.go:108-115`, `510-538`). D3 asks for both hubs and both teardowns, which is new state the plan builds. Nothing existing undoes it. **Survives.**
- **D3, packing a second hub's repositories.** `gitDirsUnder` finds every repository under the root. **Survives.**
- **D7, the `latest` entry and `measured`.** `latest` is chosen by the newest `record.Start`, and `measured` is that start time (`gatecli/report.go:313-314`). A package with a cached result records no cost (`gatecli/counters.go:313`, `346`). So a `measured` equal to the run's start does show the run reached the tests. **Survives.**
- **D8, builder cap.** `scankit.RequireFixtureBuilderCap` counts call sites in test files, and a build function's calls in a test file count. D8 covers this. **Survives.**

**Findings**

1. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D3, "it then brings the second hub's board to that pushed tip, so both boards are clean against their upstream".
   - Summary: after the fold's `commit --amend`, the second board's HEAD is no ancestor of the pushed tip, and its relocated `.lym-warp` is dirty. Neither a fast-forward nor `Bolt.Pull` can move it, because `Bolt.Pull` skips a dirty or diverged Bolt and does nothing.
   - The record never names the move, which has to be a fetch plus a hard reset (or `checkout -B`) to the upstream tip. An implementer who reaches for the production pull gets a silent skip, and the copy's second board is left behind, dirty.
   - Evidence: `internal/hubforge/template.go:478-479`; `internal/fabricengine/bolt.go:337-341`.
   - Fix: D3 states that the copy moves the second board with a git fetch and a hard reset to the board's upstream tip, never through `Bolt.Pull`. It also states that the second board's dirty binding is discarded by that reset, because it matches the folded blob.
2. **LOW, design.** Location: `_lym/discussion/decision-record.md`, D3, "the build brings the first hub's board up to the board's upstream tip".
   - Summary: the record does not say how. Through `fabricengine.Bolt.Pull`, the build would run the process-global Bolt replayer registry, and a test's `boardkit.InstallReplay` changes that registry. That is the kind of process-wide dependence the `PATTERN-test-isolation` Hub fixtures clause bars from a build ("no code whose result such a registration changes, such as a Bolt replay").
   - Evidence: `internal/fabricengine/bolt.go:337`; `pattern/PATTERN-test-isolation.md`, Hub fixtures, fourth bullet.
   - Fix: D3 names a plain git fast-forward of the first board for the build's catch-up.

Tool calls:
1. Grepped `internal/fabricengine` for the Bolt Pull and Push entry points and set-aside handling, to learn how the production path handles a diverged board; the manifest had no Bolt code.
2. Read `internal/fabricengine/bolt.go` around `Push`, `Pull` and `reportReplay`, to confirm what Pull does on a dirty or diverged Bolt.
3. Ran a scratch git check that a push to `refs/lym/heads/main` updates the tracking ref through the fetch refspec, which D2's fold relies on. It used and then removed `.scratch/gitcheck-existing-paths`.
