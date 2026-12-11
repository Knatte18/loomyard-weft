---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/open.go:201
    summary: A Codex opened session names as its temp directory's owner a directory that does not exist yet, so any concurrent lym start's sweep removes the session's TMPDIR before or while the session runs.
    fix: "In `Runner.Open` (internal/shuttleengine/open.go), create the opened session's directory with `os.MkdirAll(sessionDir, 0o755)` before the `r.launchWithTenter(spec.Role, launch, engine, sessionDir)` call, returning a wrapped error on failure; the existing `_ = os.RemoveAll(sessionDir)` on the `AddStrand` failure path already cleans it up. Then make `lymtemp.SessionDir` (internal/lymtemp/session.go) refuse an owner that does not exist: after the `filepath.IsAbs` check, `os.Lstat(owner)` and return an error naming the missing owner, and add that to its doc comment and to `pattern/PATTERN-lym-files.md`'s session-directory bullet. Its one production caller is `tenting.forAgent` (internal/tenting/tenting.go:482), whose owners (run directory, opened-session directory once created, worktree root, process run directory) all exist at call time. `TestSessionDir` must then make its gone owner with `t.TempDir()` plus a removal after `SessionDir`, and add a row asserting the refusal of a missing owner. Unverified: that the worktree and root paths `TestForAgent`, `TestCodeRunConfinement`, `TestTentReach`, `TestTentAccount` and `TestCheckStart_RefusesATentThatCanReadCredentials` pass as owner exist on disk; any that does not must pass a `t.TempDir()` path instead."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:141
    summary: The rule document and the package doc still say the sweep never touches a file, while the changed sweep now reads and removes each session directory's `<directory>.owner` file.
    fix: "In pattern/PATTERN-lym-files.md:141 and internal/lymtemp/doc.go:36, change `never touches an unprefixed entry, a file or a link` to `never touches an unprefixed entry or a link, nor any file but a session directory's owner file`."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description calls the door `two-way` and the blast radius `shuttle`, but the diff makes every lym start's sweep delete session directories, data a revert does not bring back, and reaches the operator's `lym claude` session and gate code runs, not only shuttle."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, set the `**Door:**` line to `one-way` and the `**Blast radius:**` line to `tenting`."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/lymtemp/sweep.go:70
    summary: "A dry run lists fewer candidates than the applied sweep removes: a session directory whose owner is a dead run directory under the same root is removed in the same applied pass, after that run directory, but a dry run never lists it, contradicting the doc's `lists the same candidates`."
    fix: "In `Root.Sweep` (internal/lymtemp/sweep.go), keep a set of the run directory paths judged dead in this pass (entries are read in name order, so `r…` precede `s…`), and judge a session directory gone also when its owner path is in that set. Do this by having `sessionOwnerGone` (internal/lymtemp/session.go) take that set, or return the owner it read, so Sweep can check it. Add a row to `TestSessionDir` with a session directory owned by a dead, lockless run directory past the creation grace, asserting `Sweep(false)` lists both."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/lymtemp/session.go:180
    summary: "`writeSessionOwner` keeps an existing owner file without reading it, so two owners whose paths share the name's four hash bytes silently share one directory, which is swept once the first owner is gone while the second session may still run."
    fix: "In `writeSessionOwner` (internal/lymtemp/session.go), when the owner file exists, read it and return an error naming both owners when its content differs from `owner`, and say so in `SessionDir`'s doc comment."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/lymtemp/session.go:228
    summary: An owner file whose session directory is already gone, left by a failed `os.Remove` after the directory's removal, or a `<directory>.owner.<random>` left by a crash between CreateTemp and Rename, is never swept, since the sweep only considers directories.
    fix: "In `Root.Sweep` (internal/lymtemp/sweep.go), for an `s`-prefixed entry that is a regular file whose name, cut at its first `.owner`, names no existing sibling directory, remove it as a candidate; document the case in internal/lymtemp/doc.go's sweep paragraph."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/lymtemp/run.go:19
    summary: "Three descriptions of the sweep still say it takes only run directories: the `runPrefix` comment's `the sweep considers no other entry`, internal/cleanupcli/doc.go:55 and docs/overview.md:980's temp segment."
    fix: "Change the `runPrefix` comment at internal/lymtemp/run.go:19 to `runPrefix starts every run directory's name.`; in internal/cleanupcli/doc.go:55 and docs/overview.md:980, describe the temp segment as the sweep of dead owners' run directories and of session directories whose owner path is gone."
---

### [BLOCKING] A Codex opened session's TMPDIR can be swept while it runs

**Location:** `internal/shuttleengine/open.go:201`

**Issue:** `Runner.Open` passes `openSessionDir(r.anchorPath, token)` to `launchWithTenter` as the owner of the session's temp directory (`open.go:196-201`).
`codexengine.OpenLaunch` writes nothing into that directory (`codexengine.go:350-355`), and the directory is first created by `saveOpenRecord` after `AddStrand` (`open.go:228`).
So `lymtemp.SessionDir` records an owner that does not exist, and every lym process start sweeps the root (`run.go:46`).
A sweep in that window removes the directory, so tenter's check or start meets a `tmpdir` grant on a missing path, or the live session loses its `TMPDIR`.
When `saveOpenRecord` fails, which is only logged at Warn, the owner never exists and the session's directory goes at the next sweep while the session runs.
This breaks the focus's question that the sweep never removes a live session's directory.
`SessionDir` accepts a missing owner, so nothing catches it.

### [MEDIUM] Rule document says the sweep never touches a file

**Location:** `pattern/PATTERN-lym-files.md:141`

**Issue:** The line reads `It never reads inside a live run directory and never touches an unprefixed entry, a file or a link.`, and `internal/lymtemp/doc.go:36` says the same.
Two lines above, the diff adds that the sweep removes a session directory with its owner file, and `sessionOwnerGone` reads that file.

### [MEDIUM] Merge danger understates the door and the blast radius

**Location:** `_lym/landing/summary.md`

**Issue:** The section reads `**Door:** two-way` and `**Blast radius:** shuttle`.
The summary spec makes a change that deletes data one-way, and the diff makes `Root.Sweep`, run at every lym start, delete session directories with whatever they hold.
The changed owners also cover the operator's `lym claude` session (`internal/claudecli/machine.go`) and the gate's code runs (`internal/gatecli/tenting.go` through `CodeRunConfinement`), so a wrong sweep breaks every tented start, not only shuttle's.

### [LOW] Dry-run sweep lists fewer candidates than the apply removes

**Location:** `internal/lymtemp/sweep.go:70`

**Issue:** The owner of a code run's or an operator session's directory is a run directory under the same root.
An applied sweep removes that dead run directory first and then finds the session directory's owner gone, in the same pass.
A dry run keeps the run directory, so it never lists the session directory, though `internal/lymtemp/doc.go` says it lists the same candidates, and `lym cleanup`'s dry run relies on it.

### [LOW] An owner-file collision is adopted silently

**Location:** `internal/lymtemp/session.go:180`

**Issue:** The name carries four bytes of SHA-256.
On a collision the second owner's session shares the first's directory and loses it once the first owner goes.
The change makes one owner per run rather than per worktree, so there are more names to collide.

### [LOW] Orphaned owner files are never swept

**Location:** `internal/lymtemp/session.go:228`

**Issue:** `removeSessionDirectory` removes the directory before the owner file, and `writeSessionOwner` can leave a `.owner.<random>` temp file on a crash.
`sessionOwnerGone` returns false for any non-directory, so such files stay in the temp root for good.

### [LOW] Other sweep descriptions still name run directories only

**Location:** `internal/lymtemp/run.go:19`

**Issue:** The `runPrefix` comment says the sweep considers no other entry.
`internal/cleanupcli/doc.go:55` and `docs/overview.md:980` describe the temp segment as the sweep of dead owners' run directories only, while the same `root.Sweep(apply)` call now removes session directories too.

## Rejected

- The code-scope lens raised no finding; both goal points are built, and an opened session's directory freed at worktree teardown meets the goal's "or".
- A tented process sweeping owners outside its view: tenter grants are Landlock rules, which do not hide paths from `Lstat`, and an area has its own root, so no owner is wrongly judged gone; not raised.
