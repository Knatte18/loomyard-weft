---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/forkcommands.go#writesRef
    summary: "A ref a fork writes by its full name, as in `git update-ref -d refs/heads/probe`, is never held against the fork, so the round stands."
    fix: "In `writesRef`, match a name when `name == ref` as well as when `strings.HasSuffix(ref, \"/\"+name)`. In `TestAuditClusterRound` (internal/burlerengine/cluster_test.go), add `git update-ref refs/heads/probe HEAD` as the branch-writing command of a changed-ref row that must fail with branchMade.What."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gitmark/gitmark.go#refChanges
    summary: "A branch checked out in any worktree in either mark is dropped before attribution, so `git worktree add -b probe .scratch/w` or `git update-ref` on another worktree's branch by a fork gives neither a failure nor a warning."
    fix: "In `refChanges`, stop skipping held branches: return the Change with its Ref and a new bool field on `Change`, such as `CheckedOut`, set from the present `held` test. Keep skipping only the branch either mark's own HEAD names (before.Branch and after.Branch), which the HEAD change already covers. In `judgeTarget` (internal/burlerengine/cluster.go), count such a change when a fork command writes the ref, and drop it with no warning otherwise, since its own worktree moves it. Let `writesRef` also match the branch git derives for a `worktree add` with no -b, -B or --detach: the last element of the path operand. Update the docs that state the exclusion: `Compare`'s docstring and the fork-discipline section of internal/burlerengine/doc.go. In `TestCompareNamesWhatChangedInTheWorktree`, the CommitInAnotherWorktree row then expects the flagged change; add a row to `TestAuditClusterRound` for a flagged change with and without a naming command."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shuttleengine/claudeengine/forktarget.go#IsForkSpawn
    summary: "A fork spawned by a fixer's fresh subagent opens the mark, so the fixer's own fix commits up to its self-check wait count as fork changes and halt a finished fix."
    fix: "In `IsForkSpawn`, decode the payload's `agent_id` too and return false when it is non-empty. Claude Code sets that field on a subagent's or fork's call and not on the main session's, as `HookInput` in capabilities.go documents and uses. A fork that a self-check fork spawns needs no mark of its own, since the wave is already open. State in the docstring that only the session's own spawn counts, and adjust the fork-target paragraph of claudeengine/doc.go. Add an input with `agent_id` and `subagent_type` fork to the inputs that mark nothing in `TestHookForkTargetVerbMarksTheTargetOnlyForAFork`."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/burlerengine/forkcommands.go#placementOf
    summary: "The diff writes the directory name `.scratch` as a bare literal here and as a second private constant in shuttleengine, against PATTERN-code-conventions' one named constant."
    fix: "Export the constant that internal/shuttleengine/forktarget.go declares, as `ScratchDirName`, and use `shuttleengine.ScratchDirName` in `placementOf`; package burlerengine already imports shuttleengine. The private copies in internal/fabricengine/gitexclude.go and internal/cleanupcli/scratch.go predate the diff and stay."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/burlerengine/forkcommands.go#writesRef
    summary: "A shared ref a fork changes in the target through a variable, `--all` or `--mirror` is only a warning, although the fork's command plainly writes refs there."
    fix: "Record with each entry of `refWrites` whether the call was placed outside a throwaway repository. For such a call, let `writesRef` also answer true when a word after the subcommand is unexpanded (`isUnexpandedShellWord`). For a push from any placement, also answer true when it carries `--all`, `--branches`, `--mirror` or `--tags` and its destination is no network location. Leave a call whose repository is unknown to literal names, so a loop over throwaway repositories is not charged with another session's ref. Reword the warning in `judgeTarget` and the sentence in internal/burlerengine/doc.go to match, and add the variable case as a row of `TestAuditClusterRound`."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitmark/gitmark.go#Take
    summary: "One failed read discards the whole mark, so a fork that leaves an empty nested repository makes `git add -A` fail and turns a changed HEAD, index or ref into a warning."
    fix: "Record a failed index read and a failed working-tree read in the mark as their own error fields, as `OriginError` does, and return the points that were read. In `Compare`, skip a point either mark could not read. In `forkTargetMark.compare` (internal/shuttleengine/forktarget.go), add one uncompared entry per such point beside the changes found. Add a row to `TestCompareNamesWhatChangedInTheWorktree` that runs `git init` in a new untracked directory and commits in the target, and expects the moved HEAD."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/forkcommands.go#readForkCommands
    summary: "A push behind a wrapper, inside `bash -c` or in a substitution after another word, such as `timeout 60 git push origin main`, passes with neither a violation nor a warning."
    fix: "In `readForkCommands`, when a segment's first word is not git, look for a git push in the rest of it: behind a name in `shellCommandWrappers`, after a word that opens a `$(`, `(` or backquote, and in the text of a `-c` argument of a shell in `shellCodeRunners`. Note each one found as an unplaced push, whose text says the audit cannot tell how the command runs it. Keep `echo git push` and `git log --grep push` silent, as the existing row pins. Add the wrapper, `bash -c` and `echo $(git push)` forms as `unplaced` rows of `TestReadForkCommandsNotesEachPushThatMayLeaveTheThrowawayRepositories`."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/forkcommands.go#readForkCommands
    summary: "A `git push` line in a here-document that is only text still halts the round when the body holds a backquote or `$(`, although the audit cannot tell that it ran."
    fix: "Have `splitShellSegments` tell which segments come from its second reading, the one that reads here-document bodies as commands, and stand after the line that opens the first here-document. In `readForkCommands`, note a push from such a segment as unplaced instead of outside, with a text saying it stands in or after a here-document the audit cannot rule out as shell code. Change the here-document rows of `TestReadForkCommandsNotesEachPushThatMayLeaveTheThrowawayRepositories` that reach the second reading from `outside` to `unplaced`; the rows with no such reading stay. Unverified: that each changed row still fails once the code it covers is broken."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/forkcommands.go#placementOf
    summary: "Any path with a `.scratch` element counts as a throwaway repository, so `cd .scratch && git push` or a push from a directory with no repository passes silently while git pushes the repository above it."
    fix: "For a push, treat as placed in a throwaway repository only a directory inside one the fork's commands made. Give any other directory at or below a scratch directory `placedUnknown`, so the push is a warning. Keep the present answer for `mayWriteTargetRefs` below the scratch directory, so an unrecorded throwaway repository is not charged with a shared ref, but not for the scratch directory itself. Change the row \"push from a directory under .scratch\" to `unplaced`, add a passing row that runs `git init` there first, and correct the sentence \"A throwaway repository lies under `.scratch`\" in internal/burlerengine/doc.go."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/burlerengine/cluster.go#judgeForks
    summary: "A nested spawn or write call beside a push outside a throwaway repository, or any violation beside an unattributed ref change, reports \"no target change was found\" and tells the operator to resume, hiding the other fact."
    fix: "Compute once in `judgeForks` whether any fork attempted a push outside a throwaway repository, and pass that to `wayForward` for every violation instead of the literal false or true each `broken` call gives. Keep the unattributed ref changes on `targetVerdict` and name them in `wayForward`, as changes no fork command accounts for, in place of the flat claim that no target change was found. Restore the case the base's table held: a row of `TestAuditClusterRound` with a nested spawn in one fork and an outside push in another, ending with the push way forward."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/review.go#probeTable
    summary: "The probed and resumed tables carry no ForkTargetDir, so an attached half that is relaunched for a re-prompt loses the hook, and the SeatTables docstring naming ProbeFix's table is now false."
    fix: "Apply `e.withForkTarget` to the table `probeTable` returns, and to the `fixTable` results in `ProbeFix` and `ResumeFix` (internal/burlerengine/fix.go). Then drop the wrap around `e.probeTable` in `SeatTables`, whose docstring is true again."
  - id: F12
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shedadapters/burlerfix.go#fixedExit
    summary: "The audit's warnings reach the round's usage record only on an accepted round; a violation, an unparsable review and an exhausted fix gate drop them."
    fix: "Return the warnings beside the violation from `judgeForks`, `auditClusterRound` and `auditFixRound`, and set them on the results that `concludeReview` and `concludeFix` return with an error, so `acceptReview` hands them on when it fails too. In `fixedExit`, merge `FixWarnings` into the usage record before the early return for a failed gate. On the error paths of BurlerReviewProducer.Call and BurlerFixProducer.Call, merge the result's warnings before the failure exit. Leave the Review and Fix keys unset there: the record has a review half exactly when its round is complete."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/forkcommands.go#readForkCommands
    summary: "A `cd` that is not the first command of a parenthesized group leaks out of it, so `(true; cd .scratch/r; git init); git push` places the last push in the throwaway repository."
    fix: "Make the directory unknown after any `cd` that follows a segment with an opening parenthesis or backquote in the same command: keep a flag in `readForkCommands` that turns true once `commandWords` reports `grouped`, and use it in place of the segment's own `grouped`. An anchored `cd` after the group may set the directory again only outside a group, which the split words do not show, so leave it unknown too. Add the command as an `unplaced` row."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/burlerengine/doc.go
    summary: "The package doc says a push from a throwaway repository to a network location is a warning, but a push to a named remote with a network URL is silent; it also says a push alone is read from the commands, though ref writes are too."
    fix: "In the fork-discipline section, say that only a push naming a network address in the command itself is a warning, and that one to a remote's name passes. Replace \"so that alone is read from the forks' Bash commands\" with a sentence saying the commands are read for a push and for the names of the shared refs they write."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/forktarget.go#compareForkTarget
    summary: "A review whose forks' end was not marked counts the reviewer's own lens reports as fork changes when the review file lies in an unignored part of the repository."
    fix: "In the `ignored` closure, also leave out a path that starts with the part of `lensreport.PathPattern(output)` before `<lens>` and ends in `.md`, for each output file. internal/lensreport imports only the standard library, so shuttleengine may import it without a cycle."
  - id: F16
    severity: LOW
    class: design
    origin: handler
    location: internal/burlerengine/forkcommands.go#mayWriteTargetRefs
    summary: "A `git stash` in a throwaway repository named through a variable is charged with a stash another worktree's session made, since any stash call of unknown placement counts."
    fix: "Let a `stash` call count in `writesRef` only when the audit placed it outside a throwaway repository, using the placement F5 records. A stash of unknown placement then leaves the changed stash as a warning. Add `git -C $d stash` beside a changed stash as a warning row of `TestAuditClusterRound`."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/forkaudit.go:23
    summary: "The ParentBashCommands comment still says the caller classifies git-mutating commands, a classifier the diff removed."
    fix: "Drop the parenthesis \"(caller classifies git-mutating or disallowed)\" from the comment."
---

The change replaces the reading of shell text with a comparison of the target, and both halts under `## Seen` now pass: each is a row of `TestAuditClusterRound`.
The tier0 tests of the six changed packages I named passed through the gate.
The tests above tier0, which hold the real-git tests of `gitmark` and `forktarget.go`, were not run here.
Four defects block: two let a fork's change to a shared branch through, one halts a finished fix on the fixer's own commits, and one breaks a listed constraint.

### [BLOCKING] A ref written by its full name is never attributed

**Location:** `internal/burlerengine/forkcommands.go`, `writesRef`
**Issue:** The test is `strings.HasSuffix(ref, "/"+name)`.
For the ref and the word `refs/heads/probe` it looks for the suffix `/refs/heads/probe`, which the ref does not have.
`git update-ref`, which `gitRefWriters` lists, normally takes full names, and so may a push or fetch refspec.
The round then stands with a warning that wrongly says no fork command writes the ref by name.

### [BLOCKING] A checked-out branch is dropped before anyone judges it

**Location:** `internal/gitmark/gitmark.go`, `refChanges`
**Issue:** `held` is true when either mark lists the branch as checked out.
`git worktree add -b probe .scratch/w`, run by a fork from the target, creates a branch in the target's repository that the second mark lists as checked out, so the change disappears.
A fork that moves the branch of another running worktree with `git update-ref` is hidden the same way.
The goal asks for local refs to be compared, and only a change that something else made may be left out.
The code-correctness fork confirmed in a real repository that the branch stays listed with its worktree path after the worktree's directory is removed.

### [BLOCKING] A delegate's fork opens the comparison before the self-check

**Location:** `internal/shuttleengine/claudeengine/forktarget.go`, `IsForkSpawn`
**Issue:** The hook lies in the session's settings, and Claude Code runs a session's hooks for its subagents' calls too, with `agent_id` set.
`IsForkSpawn` reads only the tool name and the subagent type.
The package doc of burlerengine says a fixer's fresh subagent may spawn forks of its own, which are part of its work and are not audited.
Such a fork opens a wave, and `MarkForkStart` keeps an open wave's first mark when the self-check forks start.
The self-check's wait then closes it, so every fix committed in between is in `Changes`.
`auditFixRound` fails the finished fix with "fork(s) changed the target", and its way forward tells the operator to undo it.
I read this from the code and did not run it in a live session.

### [BLOCKING] `.scratch` is a repeated literal

**Location:** `internal/burlerengine/forkcommands.go`, `placementOf`
**Issue:** PATTERN-code-conventions asks for "one named constant, declared once and referenced everywhere, never a repeated literal".
The diff adds the literal here and a private `scratchDirName` in `internal/shuttleengine/forktarget.go`.
The two must agree, since one decides what is a throwaway repository and the other what the comparison ignores.
The severity comes from the rule on listed constraints, not from the effect.

### [MEDIUM] A shared ref changed through a variable only warns

**Location:** `internal/burlerengine/forkcommands.go`, `writesRef`
**Issue:** `b=probe; git branch $b` in the target makes the same change as `git branch probe`, but only the second fails the round.
A push to the target with `--mirror` can delete its branches and is also only a warning.
Another session may own a changed shared ref, so attribution is needed.
But a ref-writing call placed in the target with a word the audit cannot read is strong evidence, and the goal says a difference fails the round.

### [MEDIUM] One failed read discards the whole mark

**Location:** `internal/gitmark/gitmark.go`, `Take`
**Issue:** `WorktreeTree` runs `git add -A`, which exits 128 beside an untracked nested repository with no commit; the code-correctness fork ran that case.
`Take` then returns an error, `takeForkTargetMark` keeps only its text, and `compare` returns no changes.
A fork that ran `git init probe` in the target and also committed there gets a warning.

### [MEDIUM] A push behind another word passes in silence

**Location:** `internal/burlerengine/forkcommands.go`, `readForkCommands`
**Issue:** Only a segment whose first word is git is read.
`timeout 60 git push origin main`, `env X=1 git push`, `bash -c 'git push'` and `echo $(git push)` give no violation and no warning.
The goal asks for a warning on a push the audit cannot place.
The old reading missed these forms too, but this check is now all that watches origin's refs other than the task branch.

### [MEDIUM] Text in a here-document can still halt a round

**Location:** `internal/burlerengine/forkcommands.go`, `readForkCommands`
**Issue:** When a body holds a backquote or a `$(` under an unquoted delimiter, every line of it is read as a command.
A fork that writes notes with a backquote and a line `git push origin main` gets a push placed at the starting directory, which is a hard error.
The audit does not know that this line ran, and the goal says that such a command gives a warning and never a halt.

### [MEDIUM] Any path below `.scratch` counts as a throwaway repository

**Location:** `internal/burlerengine/forkcommands.go`, `placementOf`
**Issue:** `cd .scratch && git push origin HEAD` is placed in a throwaway repository, so nothing is noted.
Git looks upward for a repository from there.
In this worktree `.scratch` links into the records worktree, so the push would leave from the records repository; with a plain directory it leaves from the target.

### [MEDIUM] The first violation hides a push or a ref change

**Location:** `internal/burlerengine/cluster.go`, `judgeForks`
**Issue:** The checks for a nested spawn and a write call run before the push check and pass `false` for `pushed`.
When another fork pushed from the target, the error says "no target change was found; way forward: resume the run" and never names the push.
The base held a table row for a nested spawn beside a push, whose way forward named the push; the diff drops it, and no `Loosened-Check:` trailer names that case.
An unattributed ref change is left out of the error the same way.

### [LOW] Probed and resumed tables lack the fork target

**Location:** `internal/burlerengine/review.go`, `probeTable`
**Issue:** An attached run takes its spec from the probed table.
`relaunchForReprompt` calls `Prepare` with that spec, which rewrites the settings without the hook.
Forks spawned after that are not marked, and with an earlier closed wave no warning says so.
It takes a restart, a lost strand and a re-prompt, so it is rare.
The `SeatTables` docstring "The fix table is the one ProbeFix builds" is also false now.

### [LOW] Warnings are dropped unless the round is accepted

**Location:** `internal/shedadapters/burlerfix.go`, `fixedExit`
**Issue:** `judgeForks` returns nil warnings with a violation, and `acceptReview` returns an empty handoff when the review does not parse.
`fixedExit` returns on a failed gate before `mergeRoundUsage`, and the producers' error exits write no warnings.
The goal asks for the warning in the round's record without that limit.
The fix half logs its warnings when there is no violation; the review half logs none.

### [LOW] A `cd` leaks out of a group

**Location:** `internal/burlerengine/forkcommands.go`, `readForkCommands`
**Issue:** `grouped` is true only for the segment that carries the opening parenthesis.
In `(true; cd .scratch/r; git init); git push origin main` the `cd` is a later segment, so the audit keeps `.scratch/r` for the last push, which the shell runs in the target.

### [LOW] The package doc claims more than the push check does

**Location:** `internal/burlerengine/doc.go`
**Issue:** `judgePush` looks at the destination word alone.
After `git clone https://host/r.git .scratch/c`, a `git -C .scratch/c push origin HEAD` reaches the network with nothing noted, while the doc calls such a push a warning.
The goal forbids a push only outside a throwaway repository, so the sentence is what needs to change.
The same section says a push alone is read from the commands, two sentences after saying that ref names are read too.

### [LOW] Lens reports count as fork changes when the end is unmarked

**Location:** `internal/shuttleengine/forktarget.go`, `compareForkTarget`
**Issue:** The reviewer saves `<review stem>.lens-<lens>.md` files beside the review after its forks.
They are not among the run's output files.
When the wait on the forks never answered ready, the review is compared with the end of its run, and these files are working-tree changes unless an ignore rule covers them.
Under `_lym` one does; a standalone review path may have none.

### [LOW] A stash of unknown placement is charged to the fork

**Location:** `internal/burlerengine/forkcommands.go`, `mayWriteTargetRefs`
**Issue:** `git -C $d stash` in a throwaway repository has unknown placement, so it counts as a possible write to the target.
A stash call matches a changed stash without any name.
When another worktree's session stashes during the round, the fork is blamed and the round halts, which the goal rules out.

### [LOW] A comment names a classifier that is gone

**Location:** `internal/shuttleengine/forkaudit.go:23`
**Issue:** The comment on `ParentBashCommands` says the caller classifies git-mutating commands.
The diff removed that classifier and corrected the same claim in the `ForkReport` comment below it.

## Focus answers

- **Ref attribution.** Missed: full names (F1), checked-out branches (F2), variables and `--mirror` (F5). A fork can be charged with another session's stash (F16).
- **What the mark counts.** lym's push of the branch's own commits, a fetch and another worktree's commit do not count. Paths an ignore rule matches and files of other worktrees are never compared, as the `Mark` type documents; the goal asks only for the target.
- **The mark's lifecycle.** Each review and fix table that starts a session carries the target. A missing or failed mark is a warning. F3, F6, F11 and F15 are the paths whose result is wrong.
- **Pushes.** F7, F9 and F13 pass in silence, and F8 can still halt on text. The two stencils forbid every push, which is stricter than the audit and does not conflict with it.
- **The two halts.** A commit named through a variable gives nothing. A push after `ln` between two repositories made by literal paths under `.scratch/` gives nothing; with the repositories named through a variable, it gives a warning.
- **Warnings.** They reach the record on an accepted round only (F12).
- **Removed tests.** The lost case that the new code still promises is the push beside another violation (F10).
- **Stale text.** F14 and F17; no stencil sentence describes the removed reading.

## Rejected

- The `Loosened-Check:` trailers carry no measured cause of their own (handler): the range's commits name two halted rounds as the cause, and the answer key asks for this cut.
- The fork-target hook is missing from the launch manifest, against PATTERN-engine-parity (handler): the hook records state and is no guard, and only an engine that can run forks has a use for it.
- A change the reviewer itself makes while its forks run counts against the forks (handler): the reviewer is told to write nothing while a fork is outstanding, and such a change is a broken rule of the round either way.
