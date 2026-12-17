---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/shellguard/straylymdirs.go:13
    summary: shellguard now imports internal/lymdirs, but PATTERN-leaf-packages closes shellguard's import set to the standard library, agentname, gateslot and langtable, and the diff widens only the package's own allowlist test and doc.go, not the constraint
    fix: "Take the directory names out of shellguard and have its caller supply them. In internal/shellguard/straylymdirs.go, add a field `DirNames []string` to StrayLymDirs (doc: the names of the directories lym keeps under the anchor alone, such as its tracked and its cache directory). Delete the package-level strayLymDirNames and use stray.DirNames in strayLymDirsRow wherever strayLymDirNames is used now. Drop the lymdirs import. In internal/shuttleengine/config.go, withStrayLymDirs fills `DirNames: []string{lymdirs.LymDirName, lymdirs.DotLymDirName}` (shuttleengine already imports lymdirs in creelhooks.go and attach.go). In internal/shellguard/rows_test.go, remove internal/lymdirs from allowedImports and fill sampleStray's DirNames. A _test.go file may import lymdirs, since TestLeafInvariant_AllowlistOnly checks non-test files only. In internal/shellguard/doc.go, change the closing sentence back to naming only the standard library and the packages that own the raw go row's environment variables. The other choice is to keep the import and have pattern/PATTERN-leaf-packages.md's internal/shellguard section admit internal/lymdirs, with its reason. That is a PATTERN change no declaration in this round covers, so it is the parent's call, not the fixer's."
  - id: F2
    severity: BLOCKING
    class: consistency
    location: internal/landingshed/straylymdirs.go#strayLymStop
    summary: "The F1 fix made strayLymStop decide from the task head's and branch point's trees, but the change description _lym/landing/summary.md still says it halts on each changed root path \"that still exists in the worktree\". Its Tests section also says the test lands \"a path the worktree no longer holds\". Both contradict the code that lands."
    fix: "In _lym/landing/summary.md, under ## Landing check, replace the sentence \"For each one whose first segment is `_lym` or `.lym` and that still exists in the worktree, it halts the landing.\" with: For each one whose first segment is `_lym` or `.lym`, it halts the landing when the task head's tree holds the path and the branch point's tree does not, whatever the worktree holds. Add one sentence naming the new `PathsAt` seam: `fabricengine.Fabric.PathsAt`, wired in `internal/loomcli` and stubbed in envkit. Under ## Tests, replace \"a path the worktree no longer holds\" with: a path the task head no longer holds, and a path the branch point already holds. Leave the rest of the description as it stands."
  - id: F3
    carries: F2
    severity: MEDIUM
    class: decision
    location: internal/landingshed/straylymdirs.go#strayLymStop
    summary: The board entry asks that a commit adding a root _lym/.lym path be refused and that the existing commit-guard tests be extended. The diff halts the landing in Finalize and extends autorun_test.go instead, leaving fabriccore.CommitGuard and TestCommitGuard untouched.
    fix: "Leave the code in place and defer this finding to the run's parent. The arbiter's ruling arbiter-r1-7770d5 already says: \"Keep the Finalize landing halt in internal/landingshed/straylymdirs.go as the entry's commit guard, tested in the existing autorun_test.go.\" Its premise holds in the code: internal/fabriccore/commitguard.go decides only which merge state refuses a commit. The finding was held by the parent, and the record has no added entry that settles it, so this round cannot resolve it. The parent either accepts the gap as the ruling states or asks for a commit-time refusal beside fabriccore.CommitGuard with rows in TestCommitGuard."
prior:
  - id: F1
    status: resolved
    answer: strayLymStop now reads ChangedPaths from the branch point to the task head and keeps a lym directory path only when PathsAt finds it in the head's tree and not in the branch point's. It no longer stats the worktree. TestFinalize_LymDirsOutsideTheAnchor stubs both trees and has the asked rows. A committed path that is removed in the worktree but not committed halts with a git rm way forward that works. A path the branch deleted but left untracked lands. A path the branch point already holds and the branch only modifies lands.
  - id: F2
    status: open
    answer: Held by the parent, and no added entry settles it. Carried as F3. The arbiter's ruling is quoted in its fix.
  - id: F3
    status: resolved
    answer: The destination may now be followed by redirects or a comment. It may be quoted with spaces in either quote. The -t value may end a flag cluster, and git mv is covered. Each spelling has a deny row in TestRows_PatternsDenyAndAllow, and the doc comment names what still passes.
  - id: F4
    status: resolved
    answer: withStrayLymDirs runs StrayLymDirs.Check, which applies checkTexts to the built row. A root or anchor holding a single quote, a double quote or a backslash leaves the row out with a warning, so no broken hook command or deny JSON is rendered on either engine.
  - id: F5
    status: resolved
    answer: The overview's Finalize passage now names the halt on an added path under the root's _lym or .lym when the anchor is a subdirectory, with git-branch removal and lym loom resume as the way forward. That matches strayLymStop.
  - id: F6
    status: resolved
    answer: The Codex passage now names the lym-dir-outside-anchor row and its condition.
  - id: F7
    status: resolved
    answer: The first segment is now compared with == against the lymdirs names, and the doc comment names the truncate -r, single-path ln -s or rsync, and -t copy-out false denies.
---

### [BLOCKING] shellguard imports lymdirs outside its closed import set

**Location:** `internal/shellguard/straylymdirs.go:13`

**Issue:** `PATTERN-leaf-packages` says: "Imports only the standard library, `internal/agentname`, `internal/gateslot` and `internal/langtable`." The new row file imports `github.com/Knatte18/loomyard/internal/lymdirs` for `LymDirName` and `DotLymDirName`. The diff adds `internal/lymdirs` to `allowedImports` in `internal/shellguard/rows_test.go` and to the import sentence in `internal/shellguard/doc.go`. That widens the package's own check but leaves the constraint unchanged, and no declared PATTERN change covers it. The import arrived in round 1, so its line is not a hunk this round changed. The constraints section says every violation of a listed constraint is BLOCKING and that a constraint wins over anything else in the prompt, which includes the incremental round's changed-hunk rule. I raise it on that ground. The file is in the changes list. Moving the names to the caller also keeps `PATTERN-lym-files` satisfied, since `lymdirs` still names both directories.

### [BLOCKING] The change description still says the landing check reads the worktree

**Location:** `internal/landingshed/straylymdirs.go#strayLymStop`

**Issue:** This round's F1 fix (commits 6b2ade29 and ce57b90f) changed `strayLymStop` to judge from the commits. The file's doc comment now says it adds "a path the task head's tree holds and the branch point's tree does not, whatever the task worktree holds". `_lym/landing/summary.md` was not updated. It still says: "For each one whose first segment is `_lym` or `.lym` and that still exists in the worktree, it halts the landing." Its Tests section also says the test lands "a path the worktree no longer holds". That is the old behaviour round 1's F1 called a defect, and the operator decides the landing from this description. The broken site is the change description. The location is the changed function whose fix made it stale, as the incremental rule asks for a regression in an untouched file.

### [MEDIUM] Commit refusal is a Finalize landing halt, not a commit guard (carried, held by the parent)

**Location:** `internal/landingshed/straylymdirs.go#strayLymStop`

**Issue:** This is carried from round 1's F2, which was held by the parent. The arbiter ruled to keep the Finalize halt as the entry's commit guard. I checked the ruling's premise against `internal/fabriccore/commitguard.go`, whose `CommitGuard` decides only which merge state refuses a commit, and the premise holds. The rules for a held finding allow a resolution only by quoting an added entry, and the record has none, so the finding stays open for the parent to close.

## Rejected

- Focus 1, how `strayLymStop` handles each traced case. Take a root path that is committed and then removed in the worktree without a commit. The head's tree still holds it, so the landing halts. The way forward (git rm, commit, `lym loom resume`) works on a path already gone from disk. Take a path the branch deleted but left untracked or ignored. It is absent from the head's tree, so it lands. A path the branch point already holds and the branch only modifies is in the base tree, so it lands. `TreeHasPath` runs `git ls-tree` over the code repo with repo-relative paths, the same way `FileAt` already does. The seam is wired in `landingDeps` through `pathsAtReader`, stubbed in envkit, and marked intentionally nil for batten. With the seam nil, the check does nothing.
- Focus 2, what the pattern passes and denies. Trailing redirects, comments, quoted destinations with spaces, `-rt` clusters and `git mv` are all denied, with rows for each. `truncate -r`, a one-argument `ln -s` or `rsync`, and a `-t` copy out are falsely denied, as the doc comment states. `touch -r <root>/_lym/ref f` is also falsely denied, a read that the doc comment's list of false denies leaves out. That is LOW at most, and an incremental round raises only BLOCKING.
- Focus 3, a root or anchor holding a quote or a backslash. `StrayLymDirs.Check` rejects any path holding `'`, `"` or `\`, so the row is left out with a warning, and the pattern's backslash and quote handling is never reached with such a path. On Windows the texts use forward slashes, so `Check` passes, and the pattern carries both spellings. The landing halt still covers a hub whose row is left out. The overview's Codex sentence does not mention that the row is left out for such paths. That is minor, below the incremental bar.
- Focus 4, the overview. The Finalize passage and the Codex passage describe the halt and the row as the code behaves, apart from the left-out case above.
- The change description's `**Blast radius:** landing`. The shell row also refuses commands in every agent session of a hub whose anchor is a subdirectory, so the word arguably names less than the diff can break. This dates from round 1 and is not BLOCKING, so it is not raised in an incremental round.
- The test doc comment of `TestFinalize_LymDirsOutsideTheAnchor` says the halt holds "whether or not the worktree holds the path", but no row puts the path in the worktree. The code reads no worktree, so the claim is true but unpinned. That is not BLOCKING.
- I did not run the gate. The verify gate already ran on this tree, and the rubric leaves test results to it.
