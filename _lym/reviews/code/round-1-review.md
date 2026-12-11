---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/panebin.go:358
    summary: The strand GUID, read from the session-writable reed.json on revive, is joined into the launch script path unchecked, so a GUID holding ../ places the script back inside the worktree and reopens the gap.
    fix: "In launchScriptPath's callers, stageLaunchScript (internal/reedengine/panebin.go) and Engine.removeLaunchScripts, refuse a strand GUID that is not one plain path element: reject a GUID that is empty, is `.` or `..`, or holds a path separator (check `filepath.Base(guid) != guid` or `strings.ContainsAny(guid, `/\\`)`). In stageLaunchScript such a GUID logs a named logger.Warn and returns composedLine unchanged, the existing degrade path, so the line is typed and no file is written. In removeLaunchScripts it logs and skips that GUID, so no file outside the launch directory is removed. Add one row to TestStageLaunchScript_WriteFailureDegrades or TestStageLaunchScript in internal/reedengine/panebin_test.go with a GUID such as `../escape`: assert the payload is the composed line and that no file exists at filepath.Join(filepath.Dir(launchDir), \"escape.sh\")."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: handler
    location: pattern/PATTERN-lym-files.md:76
    summary: "The launch scripts are a worktree's never-tracked state placed outside `.lym`, which the PATTERN-lym-files rules forbid. The rules say never-tracked state lives under `.lym`, and the machine-wide section takes only a fact of the machine rather than of one hub. The diff adds a background bullet that admits they are a worktree's state, but no declared PATTERN change licenses the departure."
    fix: "The answer key asks for a directory sessions are not granted, which no `.lym` placement gives, so the constraint and the answer key conflict and the parent decides. Choice one: the parent declares a change to PATTERN-lym-files that admits per-worktree state a confined session must not reach under the per-user lym state directory, in a named lymdirs directory. The diff then lands that declared text in PATTERN.md's entry line and in the rule lines of pattern/PATTERN-lym-files.md (the Durable and ephemeral state rule and the Machine-wide state rule), replacing the bullet at line 76. Choice two: the parent accepts the departure for this task, and the commit carries a Pattern-Departure trailer naming PATTERN-lym-files and the reason."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/shuttleengine/tenter.go:288
    summary: "Nothing enforces that the session policy leaves the new launch directory unwritable. guardedPaths, the set a session's tenter check start probes and refuses to start over, does not hold `<user state dir>/reed-launch`. A hub `_tenter/grants.yaml` that grants write on `~/.local/state`, `$HOME` or the lym state directory would start sessions that can rewrite launch scripts, reopening the gap with no refusal."
    fix: "In Runner.guardedPaths (internal/shuttleengine/tenter.go), append filepath.Join(userStateDir, lymdirs.ReedLaunchDirName), with userStateDir from standalonestate.UserStateDir(), to paths beside filepath.Dir(lymPath). Return a wrapped error naming the directory when UserStateDir fails, as the lym binary branch does. lymdirs is already imported elsewhere in package shuttleengine; standalonestate is not yet imported there, unverified whether that import is allowed by PATTERN-leaf-packages. Unverified: how tenter's check treats a guarded path that does not exist yet. The refusal text says to create a missing path before listing it read_only, so the launch directory may need an os.MkdirAll at 0o755 before the probe. Extend the guardedPaths case in internal/shuttleengine/tenter_test.go to expect the new path."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/pairteardown/teardown.go:1069
    summary: "The scripts used to go with the worktree's removal; now only Engine.Down removes the anchor's hash directory. A teardown whose task worktree is already gone ends the session through reedengine.EndSessionByName, as does any worktree removed without Down. Neither path removes `<user state dir>/reed-launch/<hash>`, so launch scripts, which carry the hub's exported pane env variables, stay in the user state directory for good."
    fix: "Add an exported reedengine function, for example RemoveLaunchScriptDir(anchorPath string) error, that resolves the same directory Engine.launchScriptDir does from anchorPath and calls os.RemoveAll on it. Have Engine.Down's cleanup call it, so both share one resolver. Call it in Teardown.endReedSession's gone branch (internal/pairteardown/teardown.go:1069) with the removed worktree's anchor path, logging a failure at Warn without failing the teardown. Unverified: that the anchor path of a removed task worktree can be computed from fabricengine.WorktreePath(t.prime, slug). Also unverified: that it hashes to the value used at launch once the directory is gone, since standalonestate.Normalize falls back to cleaning alone when EvalSymlinks fails. If either fails, fall back to a sweep of reed-launch entries whose anchor no longer exists, which needs the anchor recorded in each directory."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:8
    summary: "The change description says the anchor's hash comes from standalonestate.Derive, but after commit 5e5bf3c0 the code takes it from standalonestate.Hash8 and derives no state directory."
    fix: "In _lym/landing/summary.md line 8, replace `from `standalonestate.Derive`` with `from `standalonestate.Hash8``."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:79
    summary: "The Machine-wide state section says each record there is Go-written JSON rewritten through internal/state with its lock beside it. The launch scripts are plain-text shell files written by writeLaunchScript with no lock, and unlike the cached status line at line 82 they get no exception bullet."
    fix: "In pattern/PATTERN-lym-files.md, add to the reed launch directory bullet (line 76) that a launch script is no record: it is a plain-text script replaced atomically by rename, and it takes no lock, since one locked engine writes each anchor's directory. Make this edit together with F2's resolution."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/spawn.go:143
    summary: "When launchScriptDir fails, launchDir is empty, and the control-character refusal tells the operator to make the launch script directory \"\" writable, which names nothing."
    fix: "In launchStrandLocked (internal/reedengine/spawn.go), keep the resolution error in a variable. In the control-character refusal, name launchDir only when it resolved. Otherwise the way forward says the launch script directory could not be resolved and includes that error (wrapped with %v), before the `lym reed remove` alternative."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/standalonestate/doc.go:3
    summary: "The package doc and the standalonestate.go file header describe only the standalone session's Derive, and doc.go line 29 says Derive normalizes before hashing. The new exported Hash8, which reed now uses for hub anchors, holds that rule and goes unmentioned."
    fix: "In internal/standalonestate/doc.go, add a sentence that Hash8 answers a directory's identity alone, for a per-directory record that needs no state directory. Move the normalize-before-hashing statement at line 29 from Derive to Hash8. In standalonestate.go's file header, add that it also derives a directory's hash8 identity on its own."
  - id: F9
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/websterengine/auditseverity_test.go:116
    summary: "The row named reed launch script still uses <root>/.lym/reed/launch/guid.sh, a path reed no longer writes, so the row's name describes a file that no longer exists there."
    fix: "In internal/websterengine/auditseverity_test.go line 116, rename the row to describe what it pins, a parent write to a module's file under the worktree's .lym (for example `module scratch file`), and use a path that is not reed's former launch location, such as filepath.Join(root, \".lym\", \"reed\", \"reed.json\")."
---

### [BLOCKING] Strand GUID path traversal reopens the launch-script gap

**Location:** internal/reedengine/panebin.go:358

**Issue:** `launchScriptPath` joins `launchDir` with `strandGUID + sh.ScriptExt()` and checks nothing.
`filepath.Join` cleans `..` components, so a GUID such as `../../../../<worktree>/.lym/s` gives a path inside the worktree.
On revive the GUID comes from the loaded `reed.json` (`launchRevivedLocked`, `internal/reedengine/lock.go:108-113`).
`LoadState` (`internal/reedengine/state.go:157-169`) validates no GUID, and the package doc (`internal/reedengine/doc.go:116-118`) says that file lies within reach of the strand's own session.
A confined session can therefore steer the script back into its writable worktree and swap it before the pane shell sources it.
That is the gap the answer key asks to close.
The same input lets `removeLaunchScripts` delete any `*.sh` file the user can write.

### [BLOCKING] Launch scripts placed against PATTERN-lym-files without a declared change

**Location:** pattern/PATTERN-lym-files.md:76

**Issue:** The entry's rule says never-tracked state lives under `.lym`, and machine-wide state under the user state directory.
Its Machine-wide state rule takes only "state that is a fact of the machine rather than of one hub".
The added bullet says the scripts "are a worktree's state", so they fit neither rule.
The directive declares no PATTERN change, and no commit carries a `Pattern-Departure:` trailer.
The answer key asks for a directory sessions are not granted, which no `.lym` placement can be.
The constraint and the answer key conflict, the constraint wins, and only the parent can declare the change or accept the departure.

### [MEDIUM] No guard keeps the launch directory out of a session's write grants

**Location:** internal/shuttleengine/tenter.go:288

**Issue:** The fix holds only while no session policy grants write on the directory, as `_lym/landing/summary.md:21` itself says.
`Runner.guardedPaths` is the mechanism lym uses to refuse a session whose policy reaches a path lym runs outside every tent.
It lists lym's install directory, Bolt's config directories, the prebuilt gate binaries and git program paths.
It does not list the reed launch directory, though the pane shell sources a file there outside the tent.
A hub `_tenter/grants.yaml` with a write grant on `$HOME` or `~/.local/state` starts sessions silently, and they can rewrite the scripts.

### [MEDIUM] Launch scripts leak when a worktree goes without Down

**Location:** internal/pairteardown/teardown.go:1069

**Issue:** Before this change the scripts sat under the anchor's `.lym` and went with the worktree.
Now only `Engine.Down` removes the per-anchor directory (`internal/reedengine/lifecycle.go:971-975`).
`Teardown.endReedSession`'s gone branch calls `reedengine.EndSessionByName`, which removes nothing under the user state directory.
A worktree removed by hand or by a crashed teardown leaves its directory behind too.
Each script holds the strand's composed line with the hub's exported pane env variables (`paneEnvExports`), written 0644 into a 0755 directory.

### [LOW] Change description names Derive as the hash source

**Location:** _lym/landing/summary.md:8

**Issue:** The second commit replaced the `Derive` call with `standalonestate.Hash8`, and the description still names `standalonestate.Derive`.

### [LOW] Machine-wide section's record rules do not fit the launch scripts

**Location:** pattern/PATTERN-lym-files.md:79

**Issue:** Lines 79-81 say each record there is Go-written JSON rewritten through `internal/state` with its lock beside it.
`writeLaunchScript` (`internal/reedengine/panebin.go:397-427`) writes plain text by temp file and rename, with no lock.
The cached status line has its own exception bullet; the launch scripts have none.

### [LOW] Control-character refusal names an empty directory

**Location:** internal/reedengine/spawn.go:143

**Issue:** When `e.launchScriptDir()` fails, `launchDir` stays `""`, and the refusal's way forward reads `make the launch script directory "" writable`.

### [NIT] standalonestate docs omit Hash8

**Location:** internal/standalonestate/doc.go:3

**Issue:** The package doc and file header still describe the package as deriving a standalone session's state directory only.
The normalization rule they attribute to `Derive` now lives in `Hash8`.

### [NIT] Audit severity row named for reed's former launch path

**Location:** internal/websterengine/auditseverity_test.go:116

**Issue:** The row's name and path describe `<root>/.lym/reed/launch/guid.sh`, which reed no longer writes.

## Rejected

- Confined session steering the launch directory through `XDG_STATE_HOME` or `LYM_STATE_HOME` on a lym verb it runs: the path is then chosen by a process that already drives reed and composes the line itself. The change neither adds nor removes that reach, and the test kit (`tmuxkit.Main`) isolates the state base for every reedengine test.
- Anchor symlink replacement changing the hash: the script then lands in another anchor's hash directory, still outside every worktree and still written by lym, so nothing becomes writable.
- Closed area: the area's derived rules (`internal/areaengine/ruleset.go`) and default grants reach no part of the user state directory but the area's own, so the write fails and the launch degrades to the typed line, as the change description states.
- Test isolation: `tmuxkit.Main` points `XDG_STATE_HOME` at the run directory and clears `LYM_STATE_HOME`, so the changed reedengine tests never write the real state directory. The outside-the-worktree assertion and the rewritten write-failure fixtures check what their comments say.
- Commit 5e5bf3c0 has a subject line only: the repository's rules require no body, and the subject states the change.
