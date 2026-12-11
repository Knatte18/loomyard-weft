---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/tenter.go:369
    summary: The records and records_git_dir placeholders get the code worktree's anchor (r.anchorPath, dirs.Anchor, location.AnchorPath()), not the task's records worktree <task>-weft, so the weft gets no grant and a subpath anchor fails every tented start.
    fix: "Pass the records worktree, which configengine.Dirs.Records already holds (filled from fabricengine.RecordsWorktree in fabricengine.ConfigDirs). In internal/shuttleengine/config.go add a field `RecordsDir string `yaml:\"-\"`` beside BoltDir, documented as the records checkout paired with the worktree and empty outside a hub, and set `cfg.RecordsDir = dirs.Records` next to `cfg.BoltDir = dirs.Board` (config.go:235). In internal/shuttleengine/tenter.go pass `dirs.Records` instead of `dirs.Anchor` in CodeRunConfinement and RevivalWrap, and `r.cfg.RecordsDir` instead of `r.anchorPath` in checkTenterStart, dropping the comment that calls a hub runner's anchor the records worktree's root. In internal/claudecli/machine.go:346 pass `cfg.RecordsDir` (cfg is loaded from fabricengine.ConfigDirs(location) at machine.go:329) instead of `location.AnchorPath()`. In internal/tenting/tenting.go forAgent, fail with an error naming the placeholder when records or records_git_dir is declared and recordsRoot is empty, since dotgit.Read(\"\") would read the process cwd. Rewrite the comments that say the records worktree holds the anchor of dirs (CodeRunConfinement, RevivalWrap, PlaceholderRecords, shuttleengine/doc.go's `records` line). In internal/shuttleengine/tenter_test.go give the hub fixture a records checkout of its own with a .git entry, declare records_git_dir in its grants.yaml, and make hubLine expect that path, not worktree/sub/dir. Unverified: that every Runner in a hub gets its Config from LoadConfig with fabricengine.ConfigDirs; I did not read each NewRunner call site's config source."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/tenting/tenting.go#forAgent
    summary: Every tented child now gets a TMPDIR that is a session directory, against the PATTERN-lym-files rule that no code hands a child a TMPDIR that is not a run directory; the diff neither lands a PATTERN change nor carries a Pattern-Departure trailer.
    fix: "The constraint conflicts with the board entry, which asks for a per-session TMPDIR that lym creates under lym_temp. The constraint wins, and a run directory cannot serve, since its lock dies with the starter and Root.Sweep then removes it under the live session. The run's parent picks one: (a) declare a change to PATTERN-lym-files that admits a session directory, created 0700 with an `s` prefix, never swept, and taken as its root's like a run directory, as a child's TMPDIR, and land that text in pattern/PATTERN-lym-files.md § Temp root (lines 113-123) in this diff; or (b) drop the tmpdir fill and Confinement.TempDir from this run and file a board note for a design that keeps the rule."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/tenting/tenting.go#forAgent
    summary: The board entry asks for a per-session temporary directory for tmpdir, but the diff keys one directory on the worktree root, shared by every start from it and never swept; no ruling accepts that.
    fix: "Leave the code in place and defer to the run's parent, who either accepts the per-worktree directory, whose reason the change description gives (a revival rebuilds its line from an untrusted stored line and knows no session identity), or asks for a per-session directory along with its cleanup. Building the second needs a session key that revivals can reach, and the diff has none."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:416
    summary: The internal/lymtemp/ line of the package tree still describes the package as one locked run directory per process and the sweep, and omits the unswept session directory the diff adds.
    fix: "In docs/overview.md:416, add to the internal/lymtemp/ description: a per-key session directory, which no sweep takes, for a process that outlives its starter."
---

### [BLOCKING] records and records_git_dir get the code worktree's anchor, not the records worktree

**Location:** `internal/shuttleengine/tenter.go:369` (checkTenterStart), along with CodeRunConfinement and RevivalWrap in the same file and `internal/claudecli/machine.go:346`.

**Issue:**
- `Location.AnchorPath()` is `WorktreePath()` joined with `AnchorRel` (`internal/lymcwd/lymcwd.go:63-64`), so it is a directory in the code worktree.
- `validateToldPaths` requires a hub runner's anchor to be the worktree root or inside it (`internal/shuttleengine/run.go:243-245`).
- The records worktree is the weft sibling, `fabricengine.RecordsWorktree` (`internal/fabricengine/fabric.go:106`). `ConfigDirs` already carries it as `Dirs.Records` (`internal/fabricengine/junctionnames.go:63`). In this hub, `.lym-anchor` sits at the weft root, and the code worktree's `_lym`, `.lym` and `.scratch` are links into the weft.

With the diff:

- `records` names the code worktree, so a session gets no write grant on the weft it records into through `_lym`.
- `records_git_dir` names the code worktree's own admin directory.
- Under a subpath anchor, `dotgit.Read(<anchor>)` finds no `.git` and fails every launch, revival and code run.

The added entry reads records as "the task's records worktree (the anchor, <task>-weft)". The weft holds the anchor marker, but `AnchorPath()` is not the weft.

The test pins the wrong value: hubLine expects `records=<worktree>/sub/dir` (`tenter_test.go:206`), and its grants declare no `records_git_dir`, so the failure stays hidden.

### [BLOCKING] A session directory as TMPDIR breaks PATTERN-lym-files

**Location:** `internal/tenting/tenting.go#forAgent`, where `confinement.TempDir = sessionDir`.

**Issue:**
- `pattern/PATTERN-lym-files.md` § Temp root says: "No code hands a child a `TMPDIR` that is not a run directory."
- `Line`, `LineWithEnv` and `Argv` now set `TMPDIR` to a session directory for every start whose policy declares `tmpdir`. That covers sessions, revivals, code runs, gate runs and `lym claude run`.
- The background's list of what a process takes as its root's still names only run directories.
- No declared PATTERN change and no `Pattern-Departure:` trailer covers this.

The board entry asks for exactly such a TMPDIR, and the constraint wins over it. So the call belongs to the run's parent, and this finding is class `decision`.

### [MEDIUM] tmpdir is per worktree where the board entry asks for per session

**Location:** `internal/tenting/tenting.go#forAgent`, through `lymtemp.SessionDir(root, worktreeRoot)`.

**Issue:**
- The Goal reads "a per-session temporary directory under `lym_temp`".
- The diff makes one directory per worktree root, which every start from that worktree shares and no sweep removes.
- The change description argues the choice, but the added entry does not amend this point and no ruling records it.

### [LOW] docs/overview.md's lymtemp line omits the session directory

**Location:** `docs/overview.md:416`.

**Issue:** The package tree line still describes `internal/lymtemp/` as one locked run directory per process plus the sweep, though the diff adds an unswept session directory to the package.

## Rejected

- code-correctness LOW, the way forward in the `records_git_dir` error names the anchor's `.git`: a symptom of F1 that its fix removes, and not a defect of its own.
- code-scope F1 (BLOCKING, scope) and code-affected-set finding 2 (BLOCKING, design): the same defect as F1, merged into it.
