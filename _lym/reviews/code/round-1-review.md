---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/straylymdirs.go:66
    summary: strayLymStop judges each changed root _lym/.lym path by os.Lstat in the worktree, not by the task head that lands, so an uncommitted rm lets a committed stray path land, and a deleted-but-left-untracked or modified path halts with a way forward that fails or a message that says adds
    fix: "In strayLymStop, decide from the commits instead of the worktree. Halt only on a path whose first segment is lymdirs.LymDirName or lymdirs.DotLymDirName and that is present in the task head's tree and absent from the branch point's tree. Drop the os.Lstat test. Deps holds no seam that reads whether a path exists in a commit's tree (Deps reads ChangedPaths, MergeBase and TaskHead only). Add one beside ChangedPaths in internal/landingshed/deps.go, for example PathsAt(commit string, paths []string) ([]string, error) answering which of paths the commit's tree holds, and wire it in internal/loomcli/landingdeps.go through fabricengine.Open(l) as ChangedPaths is wired. Unverified: whether fabricengine already exposes such a tree read; if it does not, it needs one. The unwired-seam early return extends to the new seam. In TestFinalize_LymDirsOutsideTheAnchor (internal/landingshed/autorun_test.go), replace the present list with the stub's head-tree and base-tree answers. Add a row where the head holds the path but the worktree does not, which must halt. Add a row where the base already holds the path, which must land. Keep the halt text's \"adds\" wording, which is then exact."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/landingshed/straylymdirs.go#strayLymStop
    summary: The board entry asks that a commit adding a root _lym/.lym path be refused and that the existing commit-guard tests be extended; the diff instead halts the landing in Finalize and extends autorun_test.go, leaving fabriccore.CommitGuard and TestCommitGuard untouched, a reading only the writer's own summary justifies
    fix: "Leave the code in place and defer this finding to the run's parent. The parent either rules that the Finalize landing halt, tested in internal/landingshed/autorun_test.go, meets the entry's commit-refusal and commit-guard-test points, or asks for a commit-time refusal. Such a refusal would sit beside fabriccore.CommitGuard (internal/fabriccore/commitguard.go) for lym's own commits, and in a pre-commit hook for agent commits through the git shim (internal/gitshim/run.go). Its rows would go into TestCommitGuard."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/straylymdirs.go:83
    summary: The cp/mv/ln/install/rsync destination alternative needs a separator or the end of the scope right after the path, so ordinary spellings escape. Examples are a trailing redirect (mv a <root>/_lym/x 2>/dev/null), a trailing comment, a quoted destination holding a space, a clustered -rt flag and git mv. This contradicts the doc comment's claim of matching such a path as the last word.
    fix: "In strayLymDirsPattern, let the destination word be followed by further redirects (an optional fd digit, > or >>, and a word) and by a # comment before the separator or scope end. Accept a quoted destination as \\\" or ' through to its closing quote, spaces included. Let the -t alternative accept a flag cluster ending in t (-[A-Za-z]*t). Add git mv: git, its flag words, then mv in the same destination form. Add deny rows to TestRows_PatternsDenyAndAllow (internal/shellguard/rows_integration_test.go) for each spelling. If any spelling is left out, name it in the doc comment's list of what passes."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shellguard/straylymdirs.go:40
    summary: The lym directory row's steer and notice embed the root and anchor paths raw. A path holding a single quote breaks Claude's echo hook command, and one holding a double quote or backslash corrupts the deny JSON. checkTexts runs only on the zero StrayLymDirs at init, so nothing refuses such a path at launch.
    fix: "Check the row's texts where it is built. In Rows (internal/shellguard/rows.go), when stray.Root is set, run checkTexts on the built row. On an error, either leave the row out with a logger warning (unverified: shellguard's allowed imports hold no logger, so the warning would sit with the caller, withStrayLymDirs in internal/shuttleengine/config.go), or return the error so the launch refuses with the path named. The simpler second form is to have withStrayLymDirs refuse to set StrayLymDirs when either path holds one of the characters ' \" or \\, logging that the row is left out."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1875
    summary: The overview's Finalize passage names only the autorun halt after each merge of the parent. It does not name the new halt on a _lym or .lym path at a worktree root that is not the anchor.
    fix: "After the autorun sentence at docs/overview.md:1875-1876, add one sentence. It says Finalize also halts a change that adds a path under the _lym or .lym directory at the worktree root when the anchor is a subdirectory of that root. Its way forward is removing the path from the task branch, then lym loom resume."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:977
    summary: The overview's Codex passage lists which shell guard rows are conditional and on what. It leaves out the lym-dir-outside-anchor row, which a hub runner adds when the anchor is a subdirectory of the worktree root.
    fix: "In docs/overview.md:977, after the refuse-raw row's condition, add: and the lym-dir-outside-anchor row when the anchor is a subdirectory of the worktree root."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/landingshed/straylymdirs.go:63
    summary: "strayLymStop matches the first segment with strings.EqualFold, so on a case-sensitive filesystem it halts on _LYM/... or .Lym/..., which are not lym's directories. The shell pattern also falsely denies reads: truncate -r <root>/_lym/ref f, and a one-argument ln -s or rsync naming a root lym path."
    fix: "In internal/landingshed/straylymdirs.go, compare top with == against lymdirs.LymDirName and lymdirs.DotLymDirName. In strayLymDirsPattern (internal/shellguard/straylymdirs.go), keep truncate's -r/--reference value out of target, and match ln and rsync only through the destination alternative with at least two path arguments. Otherwise name these false denies in the doc comment beside the false denial it already names."
---

The diff adds a shell guard row and a Finalize landing check for `_lym` and `.lym` at a worktree root that is not the anchor.
Both are wired through every hub runner (`NewRunner`, and `NewBrokeredRunner` through it) and rendered by both engines in settings, notice and manifest.
A hub whose anchor is its root renders the same table as before.
No `BLOCKING` defect was found.
The landing check's choice of evidence (F1) and its placement against the entry's commit-guard wording (F2) are the two findings that matter.

### [MEDIUM] Landing check reads the worktree, not what lands

**Location:** `internal/landingshed/straylymdirs.go:66`

**Issue:** `strayLymStop` takes the paths that differ from the branch point to the task head, then keeps one only if `os.Lstat` finds it in the task worktree.
The landing lands the task head, not the worktree.
A root `_lym/x` that was committed and then deleted with an uncommitted `rm` is skipped and lands.
The shell row lets that `rm` through, and Finalize refuses uncommitted paths only on a detached worktree (`internal/landingshed/finalize.go:423`).
A path the branch deleted but left untracked or ignored in the worktree halts, and the way forward's `git rm` then fails on an untracked path.
A path the parent already tracks at the root, which the task only modified, halts with "the change adds".
The entry asks about a commit that adds a path.

### [MEDIUM] Commit refusal implemented as a landing halt

**Location:** `internal/landingshed/straylymdirs.go#strayLymStop`

**Issue:** The entry says a commit that adds such a path "is refused before it lands", and asks to extend the existing commit-guard tests with no new test file.
An existing commit guard exists: `fabriccore.CommitGuard` with `TestCommitGuard`, used by `internal/fabricengine/commit.go:101`.
The diff does not touch it.
It halts the landing in Finalize and adds `TestFinalize_LymDirsOutsideTheAnchor` to `autorun_test.go`.
The writer's "Design decisions" section gives a sound reason: agent commits reach the branch by routes no single commit hook sees, and every route passes Finalize.
The record holds no ruling on that reading, so the parent decides.

### [LOW] Ordinary destination spellings escape the shell row

**Location:** `internal/shellguard/straylymdirs.go:83`

**Issue:** The `destination` sub-pattern needs `[[:space:]]*` followed by a separator, a quote or the end of the scope.
So `mv a <root>/_lym/x 2>/dev/null`, a trailing `# comment`, `cp a "<root>/_lym/my file"` and `cp -rt <root>/_lym a` all pass.
`git mv` into the directory passes too, since `mv` is not in command position.
The doc comment says the pattern matches such a path "as its last word", and lists none of these among what passes.

### [LOW] Steer embeds unchecked paths

**Location:** `internal/shellguard/straylymdirs.go:40`

**Issue:** The steer concatenates `stray.Root` and `stray.Anchor`.
Claude renders it inside `echo '…'` through `denyJSON` (`internal/shuttleengine/claudeengine/settings.go:312`, `:460`), which neither escapes JSON nor guards quotes.
`init` checks only `Rows("", …, StrayLymDirs{})`, so a hub path holding `'`, `"` or `\` yields a broken hook command or deny payload, and nothing catches it.

### [LOW] Overview misses the Finalize halt

**Location:** `docs/overview.md:1875`

**Issue:** The Finalize passage lists the autorun halt after each merge of the parent, but not the new lym directory halt.

### [LOW] Overview misses the conditional row

**Location:** `docs/overview.md:977`

**Issue:** The Codex passage lists the conditional rows (python, publish, refuse-raw) and their conditions, but not `lym-dir-outside-anchor`.

### [NIT] Case folding and read-only false denies

**Location:** `internal/landingshed/straylymdirs.go:63`

**Issue:** `EqualFold` treats `_LYM` as `_lym`, which on Linux is a different directory.
The shell pattern denies some reads: `truncate -r` with a reference file under the root lym directory, and a one-argument `ln -s` or `rsync`.

## Rejected

- The second `shuttleengine#Config` seam-marker block in `internal/loomcli/wiring_darn_test.go` lacks the new marker. Whether it needs one is the reflective wiring test's call, which the verify gate decides.
- Batch leaders landing other runs' heads unchecked. A member's own Finalize runs `changeStop` before `joinQueue`, a halt inside `landUnderLock` sets the failed outcome through `keepOutOfBatches`, and a member stands only at the head its entry names. This is the same guarantee the autorun check already has.
- Standalone sessions (`NewDetachedRunner`) lack the row. PATTERN-cwd-resolution keeps detached runners for the standalone geometry, whose anchor lies outside the worktree by design, and the entry speaks of a hub.
- `strconv.Quote` on the halted paths is Go quoting, not shell quoting. The paths are for reading, and the way forward names no command line to paste, so no defect follows.
