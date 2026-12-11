```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For each function and branch the diff adds or changes, I ran one concrete input through it.

**Case list**

- `tenting.forAgent`, outside a hub (boltDir ""): returns `{Tenter}` early, creates nothing. Correct.
- `tenting.forAgent`, the path placeholders loop (worktree, bolt, records, lym_bin_dir, tenter_bin_dir) with tenterPath `/opt/bin/lym`: both bin dirs get `/opt/bin`. Correct. `records` with a hub runner's `r.anchorPath`: wrong (F1).
- `tenting.forAgent`, the gitDirs loop:
  - `git_dir` on a linked worktree: gets its admin dir. Correct.
  - `records_git_dir` with anchor `&lt;worktree&gt;/sub/dir`: `dotgit.Read` stats `sub/dir/.git` and fails, so the whole confinement fails (F1).
  - `records_git_dir` with AnchorRel ".": gets the code worktree's admin dir, not the weft's (F1).
- `tenting.forAgent`, temp branch when tempRoot fails: the error is wrapped and returned. Correct.
  - `creel_dir` with an existing `creel` dir of the user: MkdirPrivate passes. Correct.
  - `tmpdir`: SessionDir under the root, and TempDir is set. Correct.
  - Only `lym_temp` declared: no dir is created beyond the root. Correct.
- `shuttleengine.AgentConfinement`, boltDir set, `.lym` absent: ScratchDir runs first and makes `.lym` 0755, then `gate/prebuilt`, then `farm` 0700. Correct.
  - Read-only Bolt: MkdirAll errors and the error names a way forward. Correct.
  - From inside the tent the dirs already exist, so MkdirAll returns nil on the read-only mounts. Correct.
- `codeRunConfinement`: with the switch off it returns zero. With it on, recordsRoot is `dirs.Anchor`, the code worktree's anchor: same defect as F1.
- `revivalLine`: recordsRoot is `dirs.Anchor`: same defect as F1. The unwrap/filter/rewrap flow with TempDir is correct.
- `Runner.checkTenterStart`: passes `r.anchorPath`, which `validateToldPaths` (`run.go:236-245`) requires to be the worktree root or inside it. Wrong for `records` (F1).
- `claudecli.operatorLaunchInTenter`: passes `location.AnchorPath()`, i.e. `WorktreePath()+AnchorRel` (`lymcwd.go:63-65`), so the code worktree. Same defect (F1).
- `Confinement.LineWithEnv`:
  - Session + TempDir, nil env: `'env' 'LYM_TENTED=1' 'TMPDIR=…' 'sh' -c`. Correct.
  - TempDir + env holding TMPDIR: the caller's `TMPDIR="$TMPDIR"` comes later and wins in env. Consistent.
- `Confinement.Argv`:
  - TempDir set, Session false, nil env: a cloned map gets TMPDIR. Correct.
  - Caller env holding TMPDIR: TempDir overwrites it, the opposite of LineWithEnv. No Argv caller passes TMPDIR today (grep in manifest), so no finding.
- `Unwrap`:
  - `-- 'env' 'LYM_TENTED=1' 'TMPDIR=/t' 'sh' -c '…'`: unwrapped. Correct.
  - No env word: falls through to the shellWords cut. Correct.
  - `'env'` with no following `'sh' -c`: the loop ends when skipQuoted fails, returning `(line, false)`, with no infinite loop. Correct.
  - Entries `NAME="$NAME"` (unquoted, from LineWithEnv with env): skipQuoted fails and the line comes back unchanged with false. Only gate and code lines carry those, and none of them is stored as a pane line, so no finding.
  - A legacy line without the `tenter` verb: unchanged path. Correct.
- `lymtemp.SessionDir`:
  - The same key twice gives the same dir.
  - An existing dir that is not private: the MkdirPrivate error is returned.
  - Missing root: an error, and the callers always open the root first.
  - Correct.
- `lymtemp.resolveRootPath`: TMPDIR = `&lt;root&gt;/s0a1b2c3d` resolves to root. TMPDIR = `&lt;root&gt;/sfoo`, a non-session `s` entry, also resolves to root, but nothing sets TMPDIR to such an entry. Correct.
- `Runner.guardedPaths`: a UserStateDir error is reported with the new wording; the whole state dir is appended. Correct.

**Findings**

1. BLOCKING · design · `internal/shuttleengine/tenter.go:369`, `internal/shuttleengine/tenter.go:67` (CodeRunConfinement), `internal/shuttleengine/tenter.go:195` (RevivalWrap), `internal/claudecli/machine.go:346`
   - Summary: the value passed as `recordsRoot` is the code worktree's anchor (`r.anchorPath`, `dirs.Anchor`, `location.AnchorPath()`), not the records worktree `&lt;task&gt;-weft`.
   - Consequences:
     - `records` gets the code worktree, or a subdirectory of it.
     - `records_git_dir` gets the code worktree's git dir when AnchorRel is ".".
     - When the anchor is a subdirectory, `records_git_dir` fails `dotgit.Read` (`&lt;anchor&gt;/.git` is missing). The session launch, revival and code run all fail.
     - The weft worktree, which `_lym` and `.lym` link to, gets no write grant at all.
   - Evidence:
     - `lymcwd.go:58-65`: AnchorPath is `HubPath/WorktreeName/AnchorRel`.
     - `run.go:243-245`: the anchor is always inside the worktree root.
     - `fabricengine/fabric.go:106`: `RecordsWorktree` is the weft sibling.
     - `dotgit.go:95-99`: Read stats `dir/.git` only and does not walk up.
     - Hub listing: `_lym` and `.lym` are links into `…-weft`, and `.lym-anchor` sits at the weft root.
     - The decision record's added entry: records is "the task's records worktree (the anchor, &lt;task&gt;-weft)".
   - The test `tenter_test.go:203-207` pins `records=&lt;worktree&gt;/sub/dir`, so it asserts the wrong value. Its grants declare `records` but not `records_git_dir`, so the `dotgit.Read` failure goes unseen.
   - Fix direction: pass `fabricengine.RecordsWorktree(l)`, or `configengine.Dirs.Records`, which `ConfigDirs` already fills.

2. LOW · design · `internal/tenting/tenting.go:427` (forAgent gitDirs error)
   - Summary: when `records_git_dir`'s checkout has no `.git`, the error's way forward says "repair the .git entry of &lt;anchor dir&gt;". Under F1 that directory is a plain subdirectory of the worktree that was never meant to have one, so the operator is sent to fix the wrong thing.
   - Evidence: `005-internal-tenting.diff` lines 144-147.
   - This goes away with F1's fix.

**Tool calls**

1. Read `LineWithEnv`, `Unwrap`, `skipQuoted` and `cutQuoted` in full (`tenting.go:488-600`): the diff showed hunks only, and I needed the env-entry shape and the skip semantics.
2. Read gatecli `configDirs`, farmlisten `NewPaths` and the tenting `probeScript`: to check that the code-run Anchor outside a hub is harmless, and how the farm dir and a missing guarded path are handled.
3. Read `dotgit.Read`: to confirm it does not walk up from an anchor subdirectory.

I created no throwaway repositories.
