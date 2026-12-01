---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/firstparentreads.go#FirstParentPathCommits
    summary: Both git log reads inherit the user's log.showSignature, so on signed records commits the parsed stdout carries signature lines, yielding bogus SHAs from the path walk and a corrupted SHA with Position 0 from the message walk.
    fix: "In internal/gitrepo/firstparentreads.go add \"--no-show-signature\" right after \"--first-parent\" in the runChecked argument lists of FirstParentPathCommits and FirstParentMessagesContaining (git supports the flag since 2.10; toolfloor.GitFloor is 2.43.0). FirstParentSHAs runs rev-list, which ignores the setting, and needs no change. Optionally add a row to TestFirstParentReads that sets log.showSignature=true in the fixture repo over a signed commit; unverified that gitkit can make a signed commit (an ssh key from ssh-keygen with gpg.format=ssh works in a plain repo)."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:13
    summary: The new bullet says a local read runs git only for a missing go-git mode or a history-sized walk, but pinned local reads IsAncestor, CommitsNotIn, NewPathsIn, ConflictedFiles and MergeHeadPresent run git for other reasons.
    fix: "In pattern/PATTERN-gitrepo-client-boundary.md line 13 replace \"A local read runs git only where go-git lacks the mode, as first-parent blame,\" with \"A local read also runs git where go-git lacks the mode, as first-parent blame,\" and leave the rest of the bullet as it is."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The speed claims carry no before and after figures on one set-up; the before figure is the verb on 13 156 commits under the old code, the after figures are two bare git commands on 13 280 commits, and the verb after the change was not measured.
    fix: "In _lym/landing/summary.md measure `lym loom validate-discussion` (wall time and CPU seconds) on the same records branch at the merge base and at HEAD, and put both figures under `## Design decisions` in place of the bare git-command timings and the sentence \"The verb's own time after the change was not measured.\"; if the verb cannot be measured, drop the claim \"Every other caller of the two ... gets the faster walk too\" and state the git-command timings as git's own cost only."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-tests
    location: internal/fabricengine/committedfile_integration_test.go#TestAnchoredFileFirstParentHistory
    summary: The removed HistoryHoldsCommittedVersions subtest was the only assertion that a committed-history read ignores an uncommitted working-copy edit; the dropped-entry check now relies on AnchoredFileFirstParentHistory for that, and no test asserts it.
    fix: "In TestAnchoredFileFirstParentHistory's VersionsNewestFirstWithPositions subtest, after the probe's commits, write different bytes to the probe's on-disk path (filepath.Join(fabricengine.RecordsWorktree(l), l.AnchorRel, rel)) without committing, call AnchoredFileFirstParentHistory again and assert the versions' Data equal the committed contents. Unverified that the subtest's probe path is free of other steps' writes; read the subtest body first."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/loomcli/recordhistory_test.go:111
    summary: TestRecordHistoryCut derives its expected whole history with the same loop recordHistoryFrom runs and tells a cut only by inequality with it, so a cut row passes on any wrong subset.
    fix: "In TestRecordHistoryCut add a wantHistory []string field to each row holding the literal expected versions (for example []string{historyX} for the first row, []string{historyX, historyY, historyX} for AnEntryAddedAfterTheReplaceThenDropped_IsReported, []string{historyX, historyWithE} for the uncut rows), compare the result against it, and drop the computed whole slice and the cut-by-inequality check; keep wantCut only if a row still needs it. Unverified that every row still fails when recordHistoryFrom is broken."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The blast radius names loom, but the switched AnchoredFileFirstParentHistory also feeds the weaver state history in internal/weavercli/wiring.go:60.
    fix: "In _lym/landing/summary.md under `## Merge danger` change the line `**Blast radius:** loom` to `**Blast radius:** fabric`."
  - id: F7
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/sessionname_test.go:20
    summary: The unset of CLAUDE_CONFIG_DIR in writeSessionTranscript is a test-isolation fix in an unrelated package that the board entry does not license and the change description does not mention.
    fix: "Two choices for the run's parent. Accept it: the fixer adds a bullet to _lym/landing/summary.md `## What changes` naming the session-name test's isolation from the process's Claude config directory. Or remove it: the fixer deletes the t.Setenv(claudeConfigDirEnv, \"\") line and its comment line from writeSessionTranscript, and it goes to a task of its own. Unverified whether this run's gate passes without the change when the gate's environment sets CLAUDE_CONFIG_DIR."
---

### [MEDIUM] log.showSignature corrupts both git log parses

**Location:** `internal/gitrepo/firstparentreads.go:42` and `:58`
**Issue:** The reads run `git log` through `gitexec.Run`, whose child inherits the user's git config.
With `log.showSignature=true` and signed commits, `git log --format=%H` prints verification lines such as `No signature` between the SHAs.
The handler reproduced this in a throwaway repo with ssh-signed commits under git 2.53.0.
`FirstParentPathCommits` then returns `No` and `signature` as SHAs, and `FileAtRevision` fails on them, so the check errors.
In the `-z` message read, the first SHA field becomes `No signature\n<sha>`.
`positions` misses that field, so `TrailerCommits` gives `Position: 0`.
`cutAtReplace` then finds no cut, and the check reports dropped entries that a replace legitimately dropped.
Records commits go through the git CLI, so `commit.gpgSign=true` signs them.
The go-git walk this replaces never read that setting.

### [MEDIUM] The new boundary bullet's "only" contradicts existing CLI-bound local reads

**Location:** `pattern/PATTERN-gitrepo-client-boundary.md:13`
**Issue:** The bullet limits git-backed local reads to two reasons.
`IsAncestor` and `CommitsNotIn` run git because object existence does not show reachability (`internal/gitrepo/ancestry.go:2`).
`NewPathsIn`, `ConflictedFiles` and `MergeHeadPresent` also run git, and all five are pinned in `cmd/lym/gitrepoboundary_test.go`.
`internal/gitrepo/doc.go`'s new paragraph says "too" and agrees with the code; only the pattern bullet overclaims.

### [MEDIUM] Speed claims lack before and after figures on one set-up

**Location:** `_lym/landing/summary.md`
**Issue:** The description motivates the change with the verb's 37.6 s on 13 156 commits under the old code.
For the new code it reports only two bare git commands on 13 280 commits, and says the verb was not measured.
It still claims every caller "gets the faster walk".
The after cost also includes the `rev-list` call and a go-git `FileAtRevision` per changed commit, which neither figure covers.

### [LOW] No test holds that uncommitted edits stay out of the history read

**Location:** `internal/fabricengine/committedfile_integration_test.go#TestAnchoredFileFirstParentHistory`
**Issue:** `HistoryHoldsCommittedVersions` went with `CommittedAnchoredFileHistory`.
Its edited-working-copy assertion has no counterpart for the function the dropped-entry check now reads.

### [LOW] TestRecordHistoryCut's expected history is computed by the code's own formula

**Location:** `internal/loomcli/recordhistory_test.go:111`
**Issue:** `whole` is built with the same loop `recordHistoryFrom` runs.
A cut row passes for any result unequal to it.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`
**Issue:** The weaver state history at `internal/weavercli/wiring.go:60` reads the switched function too.
`loom` does not cover it.

### [LOW] Unlicensed session-name test change

**Location:** `internal/shuttleengine/claudeengine/sessionname_test.go:20`
**Issue:** Commit 82bba1e00 changes a test in an unrelated package.
The board entry asks only for the records-history walk to be faster, and the change description is silent on this change.

## Rejected

- Scope NIT on the uncut history becoming first-parent (`internal/loomcli/projectrecord.go`): the change is inert.
  `internal/fabricengine/merge.go:2` says the weft never takes part in a merge, and `integrateweft.go` replays local commits onto the upstream, so the records branch stays linear and both reads return the same versions.
  The change description discloses the change.

## Focus answers

- Parsing under git config: `log.showSignature` breaks both `git log` reads (F1).
  `log.decorate` and `format.pretty` do not touch `%H` or `%B` with an explicit `--format`.
  `rev-list` ignores `log.showSignature`.
  A trailing newline or NUL is harmless: `strings.Fields` discards it, and the `-z` split ignores the trailing empty field.
  Replace refs and shallow history affect git and the old walk alike, or are not reached on a records worktree.
- `FirstParentPathCommits` against the go-git walk: merges are compared with their first parent alone, a deletion and a mode-only change both count, and the `:(literal)` pathspec keeps globs literal.
  `TestFirstParentReads` drives each of these.
  Every returned SHA lies on the first-parent line read from the same tip, so `positions` holds it, except in the F1 case.
- `TrailerCommits`: a carrier contains `key:` literally, so the grep returns a superset of the carriers, and `parseTrailerValue` filters it as before.
  Order and positions match the old walk.
- Uncut history and merges: inert, since the weft never merges (see Rejected).
- Leftover references: none in code, specs or pattern files.
  `docs/research/hub-services-cpu-profile.md` names `CommittedAnchoredFileHistory`, but it is a measurement report.
  Discussion rows, Darn-Write's guard and decision add all reach the check through `recordHistory`, which runs no go-git walk any more; the per-version `FileAtRevision` reads remain.
- Pattern and doc.go: see F2.
- Scope: the pattern bullet is a rule-document edit the new git reads force.
  The session-name test change is F7.
- Root-Cause: the board entry asks for a faster check, not a bug fix, so no trailer is due.
  No `Loosened-Check:` is due either: the removed subtest's subject was deleted, and the gap it leaves is F4.
  A cut that equals the whole history behaves the same as no cut, so the rewritten assertion loses nothing there.
- Summary: see F3 for the figures and F6 for the blast radius.
  The `two-way` door holds, since no record format, config meaning, data deletion or outward push changes.
