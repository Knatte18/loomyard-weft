---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "shuttleengine.LoadConfig sets cfg.RecordsDir = dirs.Records, which fabricengine.ConfigDirs fills from RecordsWorktree (the <task>-weft sibling). checkTenterStart, CodeRunConfinement (codeRunConfinement), RevivalWrap (revivalLine) and claudecli's operatorLaunchInTenter all pass that field to AgentConfinement. forAgent refuses a declared records or records_git_dir with an empty recordsRoot before dotgit.Read runs."
  - id: F2
    status: open
    answer: "The parent's ruling parent-696837 asks for the PATTERN change landed in this diff. The range touches no file under pattern/, and pattern/PATTERN-lym-files.md § Temp root still reads \"No code hands a child a `TMPDIR` that is not a run directory.\""
  - id: F3
    status: open
    answer: "The record's ruling parent-dfbf2b keeps the per-worktree session directory, but no Added after Discussion entry settles F3, and a held finding resolves only by quoting such an entry's title, so it is carried."
  - id: F4
    status: resolved
    answer: docs/overview.md's internal/lymtemp/ line now names the per-key session directory that no sweep takes.
findings:
  - id: F1
    carries: F2
    severity: BLOCKING
    class: design
    location: "internal/tenting/tenting.go#forAgent"
    summary: "forAgent hands every tented child a session directory as TMPDIR (Confinement.TempDir from lymtemp.SessionDir), but pattern/PATTERN-lym-files.md § Temp root still says no code hands a child a TMPDIR that is not a run directory, and its Rule line puts every temp dir under the run dir; ruling parent-696837 ordered the PATTERN change landed in this diff, and the range touches no file under pattern/."
    fix: "Leave the code in place and edit pattern/PATTERN-lym-files.md § Temp root (fix site outside the changes file, as the ruling orders). (1) Change the Rule line `Rule: Creating temp file or dir: under `internal/lymtemp`'s run dir, never `os.TempDir()`. (test)` so it also admits a session directory, e.g. `Rule: Creating temp file or dir: under `internal/lymtemp`'s run dir, or its session dir for a process that outlives its starter; never `os.TempDir()`. (test)`. (2) Replace the bullet sentence `No code hands a child a `TMPDIR` that is not a run directory.` with text saying no code hands a child a TMPDIR that is not a run directory or a session directory. (3) Add a bullet after the run-directory bullet: a session directory is `s` plus the first four bytes of the SHA-256 of a caller's key, hex-encoded, made by `lymtemp.SessionDir` under the root, created 0700 and refused unless it is the user's private directory; it is for a process that outlives its starter and so holds no run directory's lock, such as a confined agent session, which takes it as TMPDIR; a process whose system temp directory is a session directory takes the root above it as its own, as for a run directory; and it stays until the root is cleared. (4) In the `Root.Sweep` bullet, state that the sweep takes only `r`-prefixed entries, so it never takes a session directory. Unverified: whether a test compares the Rule line against PATTERN.md or another file; I did not read the pattern lint, so run the guard step after the edit."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: decision
    location: "internal/tenting/tenting.go#forAgent"
    summary: "The board entry asks for a per-session temporary directory for tmpdir, but forAgent keys one session directory on the worktree root, shared by every start from it and never swept; ruling parent-dfbf2b keeps that, but no Added after Discussion entry in the decision record settles it."
    fix: "Leave the code in place and defer to the run's parent. The parent picks one: (a) accept the per-worktree session directory, which ruling parent-dfbf2b already does, by recording it as an Added after Discussion entry in the decision record; or (b) ask for a per-session directory and its cleanup, which needs a session key a revival can reach, and the code has none."
---

### [BLOCKING] The session-directory TMPDIR still contradicts PATTERN-lym-files § Temp root

**Location:** `internal/tenting/tenting.go#forAgent`; the fix site is `pattern/PATTERN-lym-files.md` § Temp root.

**Issue:** `forAgent` sets `values[PlaceholderTmpdir]` and `confinement.TempDir` to `lymtemp.SessionDir(root, worktreeRoot)`.
`LineWithEnv` and `Argv` then set `TMPDIR` to that directory inside the confinement.
§ Temp root's Rule line places every temp dir under `internal/lymtemp`'s run dir.
Its bullet still reads "No code hands a child a `TMPDIR` that is not a run directory."
A session directory is not a run directory.
Ruling parent-696837 settled the conflict by ordering a declared PATTERN change in this diff:
a session directory, created 0700 with an `s` prefix, never swept, taken as its root's like a run directory, and allowed as a child's `TMPDIR`.
`git diff --stat` over the range lists no file under `pattern/`, and no commit carries a `Pattern-Departure:` trailer.
The code matches what the ruling admits: the `s` prefix, 0700 via `MkdirPrivate`, `sweep.go` taking only `runPrefix` entries, and `resolveRootPath` taking a session directory as its root's.
Only the PATTERN text is missing.

### [MEDIUM] The per-worktree session directory has no settling decision-record entry

**Location:** `internal/tenting/tenting.go#forAgent`

**Issue:** `forAgent` calls `lymtemp.SessionDir(root, worktreeRoot)`, so every start from one worktree shares one `TMPDIR`, where the board entry asks for a per-session directory.
Ruling parent-dfbf2b keeps that, but a held finding closes only on an Added after Discussion entry, and the record holds none for it.

## Focus answers

- Records placeholders: `records` and `records_git_dir` come from `configengine.Dirs.Records`, which `fabricengine.ConfigDirs` fills from `RecordsWorktree`, the `<task>-weft` sibling.
  The code worktree's anchor is no longer used.
  Every start path reads that value through `Config.RecordsDir`: `checkTenterStart`, `codeRunConfinement`, `revivalLine` and `operatorLaunchInTenter`.
  Every production `CodeRunConfinement` and `RevivalWrap` caller builds its dirs from `fabricengine.ConfigDirs`, apart from gatecli's `configDirs` helper, which I did not trace to its end.
  `forAgent` refuses a declared records placeholder with an empty root before `dotgit.Read` can read the process cwd.
  tenter's lym-agent policy (`tenter/cli/testdata/lym-agent/grants.yaml`) describes `records` as "The task's records worktree, <task>-weft" and `records_git_dir` as the records worktree's admin directory, which matches `geometry.GitDir`.
- `tenter_test.go` fixture: the hub's `grants.yaml` declares `records` and `records_git_dir`.
  `hubLine` expects `records=<records>` and `records_git_dir=<records>/.git`, both paths of the fixture's own records checkout.
  An anchor-derived value would fail the comparison.
  That fixture's records checkout is a main checkout, where the git directory and the common directory coincide.
  `TestForAgent`'s `SetsTheGitDirsOfTheWorktreeAndItsRecords` row uses a linked checkout, where they differ, so the git directory reading is pinned there.
- TMPDIR against § Temp root: not settled; carried as F1 above.
- Session-directory key: one directory per worktree root, not per session.
  Ruling parent-dfbf2b accepts that, but no added entry settles it, so it is carried as F2 for the parent.

## Rejected

- `AgentConfinement` builds the farm directory as `filepath.Join(boltDir, lymdirs.DotLymDirName, lymdirs.FarmDirName)` instead of through a scratch accessor.
  That leans against PATTERN-lym-files' "No engine derives its own `.lym` path".
  The hunk is unchanged since round 1, and an incremental round raises new findings only on changed hunks, so it is noted here and not raised.
- The guarded path widening from the launch-script directory to the whole per-user state directory: the probe counts a directory writable when anything beneath it is.
  tenter's lym-agent policy grants `~/.local/state/lym` read-only, and its comment says a state-writing verb fails inside a session.
  The widening therefore refuses no launch the policy allows, and it is what the board entry asks for.
- `Unwrap`'s new loop over quoted words after `'env'` stops at an unquoted `NAME="$NAME"` entry and returns the line unchanged.
  Only code-run lines that `LineWithEnv` builds carry such entries, and no stored pane line does, so revivals are unaffected.
