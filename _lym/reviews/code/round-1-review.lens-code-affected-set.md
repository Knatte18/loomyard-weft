```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set, covering what the diff's changes force outside the lines it touches. I listed the set for each change and wrote up each member the diff leaves wrong.

**Per change, the set and whether the diff covers it**

1. **`tenting.ForAgent` signature (adds `recordsRoot`).** Callers are `shuttleengine.AgentConfinement` and `TestForAgent` through `ForAgentUnder`. Covered.
2. **`codeRunConfinement`, `revivalLine` and `checkTenterStart` pass a records root (`dirs.Anchor`, `r.anchorPath`, `location.AnchorPath()`).**
   - Readers of that value: tenter's `records` and `records_git_dir` grants, `configengine.Dirs.Records` (`layers.go:25,44`), filled from `fabricengine.RecordsWorktree` (`junctionnames.go:63`), and the tests at `tenter_test.go:206,292,379`.
   - Not covered: the existing `Dirs.Records` field goes unused, and `Dirs.Anchor` gets read instead (finding 2).
3. **New `AgentConfinement` and its directory creation.**
   - Callers: `claudecli/machine.go:346`, `codeRunConfinement`, `revivalLine`, `checkTenterStart`.
   - Paths: `configengine.ScratchDir`, `gateslot` `PrebuiltDir`, and the farm dir. `farmlisten/state.go:35` builds the farm dir from `HubScratchDir` + `FarmDirName`, which gives the same path.
   - Covered.
4. **`Confinement.TempDir` and TMPDIR in `Argv` and `LineWithEnv`.**
   - Consumers: `claudecli/machine.go:351`, `hardencli/cli.go:76`, `cardverify/runner.go:106`, `gaterun/child_unix.go:40`, `driftengine/steprun.go:145`, `languageconfig/renamecheck.go:70`, and `runShellCheck` (`tenting.go:750`).
   - None of them sets TMPDIR in its own `inside` env; outside tests, only farmserve sets TMPDIR.
   - The rule document is not covered (finding 1).
5. **`lymtemp.SessionDir` and the `s` prefix in `resolveRootPath`.**
   - Readers: `Root.Sweep` (skips names without the `r` prefix), cleanupcli's temp segment (calls `Sweep`), `TestResolveRootPath`, `TestSessionDir`.
   - Docs: `internal/lymtemp/doc.go` is covered. `pattern/PATTERN-lym-files.md` § Temp root is not (finding 1), and neither is the `internal/lymtemp/` line of `docs/overview.md` (finding 3).
6. **`Unwrap` reads past `env` variables.** The only readers are `shuttleengine/tenter.go` `revivalLine` and the tests (grep found no other user of `tenting.Unwrap` or `LYM_TENTED=1`). Covered.
7. **`guardedPaths` probes the whole user state dir.**
   - Readers: `TestRunner_StartsSessionsInTenter` want list, `shuttleengine/doc.go:71`, `docs/overview.md:767`.
   - The gitexec `HooksDir` lies under `UserStateDir`.
   - Remaining "launch script directory" strings in reedengine name reed's own directory and are correct.
   - Covered.
8. **Placeholder list in docs.**
   - `shuttleengine/doc.go:54-60` and `docs/overview.md:763-766` are updated.
   - No other doc or comment still lists only the old four placeholders (grep for `bolt_git_common_dir` found only the updated sites).
   - Covered.
9. **Commit messages and departures.** No `Pattern-Departure:` trailer appears on either commit (`fb0df88ac`, `2f5076547`), so nothing excuses finding 1.

**Findings**

1. **BLOCKING, consistency.**
   - Where: `internal/tenting/tenting.go` (`forAgent` sets `confinement.TempDir = sessionDir`), together with `pattern/PATTERN-lym-files.md:117-119`.
   - Summary: the diff hands every tented child a TMPDIR that is a session directory, not a run directory. That breaks the PATTERN-lym-files rule text, quoted word for word: "No code hands a child a `TMPDIR` that is not a run directory."
   - The same section's line 117 still says only a run directory is taken as the root's.
   - The diff neither updates the background nor carries a `Pattern-Departure:` trailer.
   - Evidence: `pattern/PATTERN-lym-files.md:113-123`, diff `005-internal-tenting.diff:173-179`, `003-internal-lymtemp.diff:31`.
2. **BLOCKING, design.**
   - Where: `internal/shuttleengine/tenter.go` `CodeRunConfinement` and `RevivalWrap` (`dirs.Anchor`), and `checkTenterStart` (`r.anchorPath`). Also `internal/claudecli/machine.go:346` (`location.AnchorPath()`).
   - Summary: the value passed as `recordsRoot` is the anchor. `Location.AnchorPath()` is `WorktreePath()+AnchorRel` inside the code worktree, and `NewRunner` requires the anchor inside the worktree. So `records` and `records_git_dir` resolve to the code worktree and its git dir instead of the `&lt;task&gt;-weft` records worktree that the ruling and tenter's policy name.
   - The records checkout already exists as `configengine.Dirs.Records`, filled from `fabricengine.RecordsWorktree`.
   - The doc comments that claim "the records worktree beside it holds the anchor of dirs" are false for the same reason, and the test pins `records` at `worktree/sub/dir`.
   - Evidence: `internal/lymcwd/lymcwd.go:63-64`, `internal/shuttleengine/run.go:243-245`, `internal/configengine/layers.go:25,44`, `internal/fabricengine/junctionnames.go:61-63`, `tenter_test.go:206`, and this hub's `.lym-anchor`, which sits at the weft root.
   - Overlaps code-correctness; reported because the affected set holds the right value already.
3. **LOW, consistency.**
   - Where: `docs/overview.md:416`.
   - Summary: the `internal/lymtemp/` line still describes the package as one locked run directory per process plus the sweep. It does not mention the new unswept session directory.
   - Evidence: `docs/overview.md:416`, `internal/lymtemp/session.go`.

**Tool calls**

1. grep for stale placeholder or launch-script wording and test callers of the changed signatures: the context had no repo-wide search for these.
2. grep of `pattern/PATTERN-lym-files.md` and `docs/overview.md` for temp-root and state-probe text: the context had not read those docs.
3. grep for other readers of the wrapped line (`LYM_TENTED=1`, `tenting.Unwrap`) and for `Dirs.Records`: callers outside the manifest.
4. grep of the `configengine` `Records` field definition: the previous call's pattern missed it.
5. `sed` of `PATTERN-lym-files.md:100-135` and grep of `cmd/lym/baretemp_test.go`: I needed the full Temp root rule text.

I created no throwaway repositories.
