```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces the diff `01bd1295c..HEAD` to the decision record's goal points and its `Added after Discussion` entry.

**Decisions**
- G1, Goal "Fill every placeholder tenter's policy uses" (`git_dir`, `records`, `records_git_dir`, `account_dir`, `lym_bin_dir`, `tenter_bin_dir`, `lym_temp`, `creel_dir`, `tmpdir` as TMPDIR).
- G2, Goal "Create each directory a declared placeholder names before the session starts".
- G3, Goal "Probe lym's per-user state directory".
- A1, Added after Discussion (parent, 2026-12-11): drop `account_dir`; `records` is the task's records worktree (`&lt;task&gt;-weft`) and `records_git_dir` is its git admin directory; `lym_temp` is the temp root; `creel_dir` is creel's socket root.

**Changes → decision**
- C1, the new `Placeholder*` constants and the `forAgent` fill loops and git-dir table (`internal/tenting/tenting.go`) → G1, A1.
- C2, `Confinement.TempDir` and `TMPDIR` in `LineWithEnv` and `Argv` → G1 (`tmpdir` as TMPDIR).
- C3, `lymtemp.SessionDir`, `sessionPrefix` and the `s` rule in `resolveRootPath` → G1 (`tmpdir`). The `resolveRootPath` rule is forced by C2: without it, a lym verb inside the session opens a nested temp root.
- C4, `Unwrap` reading past the `env` words → forced by C2, since a stored line now carries `'env' … 'TMPDIR=…'`.
- C5, `shuttleengine.AgentConfinement` creating Bolt's `.lym/config`, `.lym/gate/prebuilt` and `.lym/farm` → G2.
- C6, `recordsRoot` plumbed through `CodeRunConfinement`, `codeRunConfinement`, `RevivalWrap`, `revivalLine`, `checkTenterStart` and `claudecli.operatorLaunchInTenter` → G1, A1.
- C7, `guardedPaths` guarding the whole `UserStateDir` → G3.
- C8, docs (`docs/overview.md`, `shuttleengine/doc.go`, `lymtemp/doc.go`, the comments in `tenter.go` and `tenting.go`) → forced by C1, C2, C3, C5 and C7.
- C9, tests (`tenting_test.go`, `tenter_test.go`, `root_test.go`, `root_unix_test.go`, `export_test.go`) → forced by C1, C2, C3, C5 and C7.
- No change traces to nothing.

**Decision → changes**
- G1: C1, C2, C3 and C6. `tmpdir` is per worktree, not per session (F2). `account_dir` is dropped per A1.
- G2: C5, plus the temp-root directories in C1.
- G3: C7.
- A1: C1 and C6 cover the `account_dir` drop, `lym_temp` and `creel_dir`. The `records` and `records_git_dir` readings are not built (F1).

**Findings**

F1. Severity BLOCKING, class `scope`.
- Location: `internal/shuttleengine/tenter.go:56` (CodeRunConfinement passes `dirs.Anchor`), `:195` (RevivalWrap passes `dirs.Anchor`), `:369` (checkTenterStart passes `r.anchorPath`) and `internal/claudecli/machine.go:346` (`location.AnchorPath()`).
- Summary: `records` and `records_git_dir` get the anchor, which is a directory inside the code worktree, not the task's records worktree `&lt;task&gt;-weft` that A1 names. The weft gets no grant, and `records_git_dir` names the code worktree's own git directory.
- Evidence:
  - `internal/lymcwd/lymcwd.go:63-64`: `AnchorPath()` is `WorktreePath()` joined with `AnchorRel`.
  - `internal/lymcwd/anchor.go:182`: the marker is only *read* from the weft sibling.
  - `internal/fabricengine/fabric.go:106`: `RecordsWorktree` is the weft path.
  - `internal/fabricengine/junctionnames.go:61-63`: `ConfigDirs` holds `Anchor: l.AnchorPath()` and a separate `Records: RecordsWorktree(l)`, so `dirs.Records` is available but unused.
  - `internal/shuttleengine/run.go:243-245`: a hub runner's anchor always lies at or below the worktree root.
  - Hub listing: `.lym-anchor` sits in `tenter-placeholders-state-probe-weft/`, while the code worktree's `_lym`, `.lym` and `.scratch` are links into the weft.
  - `tenter_test.go` hubLine pins `records=&lt;worktree&gt;/sub/dir`.
- Fix:
  - Pass the records worktree: `dirs.Records` in CodeRunConfinement and RevivalWrap, `fabricengine.RecordsWorktree(location)` in claudecli, and a records path told to the Runner instead of `anchorPath`.
  - Correct the test expectation, and the comments that call the anchor the records worktree root.

F2. Severity MEDIUM, class `scope`.
- Location: `internal/tenting/tenting.go` forAgent (`lymtemp.SessionDir(root, worktreeRoot)`) and `internal/lymtemp/session.go:25`.
- Summary: the Goal asks for a per-session temporary directory for `tmpdir`. The diff makes one directory per worktree root, which every start from that worktree shares and no sweep removes. A1 does not amend this point; only the change description's own design note justifies it, and no recorded ruling does.
- Evidence: decision-record.md line 20 (Goal: "a per-session temporary directory under `lym_temp`"); decision-record.md line 39 (A1 is silent on `tmpdir`); `_lym/landing/summary.md` Design decisions ("keyed by the worktree root").
- Fix: make the directory per session, or defer to the run's parent for a ruling that accepts the per-worktree directory.

Tool calls:
1. Read `internal/lymcwd/lymcwd.go` 74-135 and grepped `internal/lymcwd/anchor.go` for its weft use. My context held `AnchorPath()` but not how Resolve and NamedWorktree get `AnchorRel` from the weft marker; I needed that to confirm whether the anchor lies in the code worktree or the weft.

I created no throwaway repositories.
