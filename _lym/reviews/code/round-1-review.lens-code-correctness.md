```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code the diff changes, by running one concrete case through each function, branch and error path.

I traced every case by hand from the source. Only the two git behaviours in F2 and F3 were run for real, in a throwaway repository.

## Cases run

**`internal/burlerengine/forkcommands.go`**

| Function or branch | Case | Result |
|---|---|---|
| `commandWords` | `out=$(git push)`, `(git push)`, a lone `(`, an empty segment | correct |
| `commandWords` | `timeout 60 git push`, `env GIT_DIR=x git push`, `echo $(git push)` | wrong, F5 |
| `readForkCommands`, cd branch | `(cd .scratch/r; git push)` | correct (unplaced) |
| `readForkCommands`, cd branch | `(true; cd .scratch/r); git push` | wrong, F9 |
| `readForkCommands`, here-document bodies | body as data, body fed to bash | correct |
| `readForkCommands`, here-document bodies | data body holding a backquote and a `git push` line | wrong, F6 |
| `changedDirectory` | no argument, `-`, a relative path after an unknown directory, an anchored path | correct |
| `parseGitCall` | trailing `-C`, `--git-dir=x`, `--git-dir x`, `-h` | correct |
| `follow` | `init` with no operand, `clone` with 0, 1 and 2 operands, `worktree add -b br p` | correct |
| `record` | `.`, `..`, `../x`, unknown directory with a relative and an anchored operand | correct |
| `placementOf` | nested roots, a worktree added from the target | correct |
| `placementOf` | the directory `.scratch` itself, or a subdirectory with no repository | wrong, F4 |
| `judgePush` | `--repo=url`, `--repo url`, a `file:` URL, a direct URL | correct |
| `judgePush` | a named remote whose URL is on the network | wrong, F7 |
| `mayWriteTargetRefs` | `branch --list x`, `stash list`, a push from a throwaway repository | correct |
| `writesRef` | `branch probe`, `HEAD:probe`, `heads/probe`, `stash` | correct |
| `writesRef` | `refs/heads/probe` | wrong, F1 |
| `cloneDirectoryName`, `isNetworkLocation`, `gitOperands` | trailing `/`, `host:r.git`, `--` | correct |

**`internal/burlerengine`, other files**

| Function or branch | Case | Result |
|---|---|---|
| `judgeTarget` | no forks, nil target, end unmarked for review and for fix, earlier wave changed | correct |
| `wayForward` | nil target, changed target, push with a clean target | correct |
| `wayForward` | an unattributed ref change beside another violation | wrong, F8 |
| `judgeForks` | order of the checks | correct |
| `judgeForks` | warnings present when a violation is returned | lost, F10 |
| `auditClusterRound`, `auditFixRound` | nil audit, wrong count, all subagents fresh | correct |
| `withForkTarget` | solo seat, empty `RepoRoot`, `Review`, `Fix`, `SeatTables` | correct |
| `withForkTarget` | `ProbeReview`, `ResumeReview`, `ProbeFix`, `ResumeFix` | not applied, F11 |
| `splitShellText` | `&&`, `\|\|`, `\|&`, `&>`, `2>&1`, trailing operator | correct |
| `resolveShellPath` | `$x`, `~/r/..`, absolute, relative | correct |
| `isPrefixAssignment` | `=x`, `A+=b`, `1a=b` | correct |

**`internal/gitmark`**

| Function or branch | Case | Result |
|---|---|---|
| `Take` | unborn HEAD, detached HEAD, no origin, origin unreachable | correct |
| `Take` | the tree read fails | wrong, F3 |
| `indexDigest` | empty index, refreshed file times | correct |
| `Compare` | identical marks, every changed path ignored | correct |
| `refChanges` | nil refs, created, deleted, moved | correct |
| `refChanges` | a branch checked out in only the after mark, or moved from outside its worktree | wrong, F2 |
| `originMoved` | deleted, own commits, unknown object, first push | correct |
| `describeMove`, `shortObject`, `nameSome` | empty object, 5 and 6 paths | correct |

**`internal/shuttleengine`, its Claude engine, `internal/shuttlecli`, `internal/shedadapters`**

| Function or branch | Case | Result |
|---|---|---|
| `MarkForkStart` | parallel hooks, a second hook in an open wave, a failed mark | correct (the lock serialises them) |
| `markForkEnd` | no record, wave already closed, read error | correct |
| `AwaitForks` | not ready, read error, mark error | correct |
| `compareForkTarget` | no file, unreadable file, open last wave | correct |
| `compareForkTarget` | lens reports written before an unmarked end | wrong, F12 |
| `forkTargetMark.compare` | either mark failed, either origin read failed | correct as written; F3 lies in what "failed" covers |
| `addPreToolUseEntry`, `addForkTargetHook`, `IsForkSpawn` | no `PreToolUse` key, a path with a space, fresh subagent, malformed input | correct |
| `hookForkTarget` | empty input, unknown engine | correct (reports it, exits 0) |
| `acceptedExit`, `fixedExit` | done round, terminal gate | correct |
| `fixedExit` | gate failed after its re-prompts | warnings lost, F10 |

## Findings

**F1. BLOCKING, design, `internal/burlerengine/forkcommands.go`, `writesRef`.** A ref written by its full name is never attributed to the fork.
- The test is `strings.HasSuffix(ref, "/"+name)`. For ref `refs/heads/probe` and the word `refs/heads/probe`, it looks for the suffix `/refs/heads/probe`, which the ref does not have.
- So these all go unattributed:
  - `git update-ref -d refs/heads/probe`
  - `git update-ref refs/tags/v1 <sha>`
  - `git push . HEAD:refs/heads/probe`
  - `git fetch . HEAD:refs/heads/probe`
- `update-ref` is listed in `gitRefWriters` and is normally given full names.
- The round stands, with the false warning "no fork command writes it by name".
- Fix: also match `name == ref`, and add a row to `TestAuditClusterRound`.
- Evidence: `forkcommands.go`, `writesRef` and `gitRefWriters`; `cluster.go`, `judgeTarget`.

**F2. MEDIUM, design, `internal/gitmark/gitmark.go`, `refChanges`.** A checked-out branch is dropped with no change and no warning, even when a fork made or moved it.
- `held` is true when the branch is checked out in either mark, the after mark included.
- `git worktree add .scratch/w` run from the target creates branch `w` in the target's repository. The after mark lists `w` as checked out, so the change vanishes.
- I ran this in a throwaway repository: after `rm -r` of the worktree directory, `for-each-ref` still reports a `worktreepath` for the branch.
- `git update-ref refs/heads/main <sha>` on a branch that another worktree holds is hidden the same way.
- The drop happens before `judgeTarget`, so a fork command that names the branch cannot count either.
- Fix: return these changes with their ref and a checked-out flag, and let the attribution decide. At the least, do not exempt a branch that is absent from the before mark.
- Evidence: `gitmark.go`, `refChanges` and `Take`; `internal/gitrepo/refscan_inprocess.go:202-238`.

**F3. MEDIUM, design, `internal/gitmark/gitmark.go`, `Take`.** One failed read discards the whole mark, so a changed HEAD, index or ref becomes only a warning.
- `WorktreeTree` runs `git add -A`. I ran that beside an untracked nested repository with no commit: it exits 128 with "does not have a commit checked out".
- So a fork that leaves such a repository in an unignored path, for example `git init probe`, makes the after mark fail.
- `forkTargetMark.compare` then returns no changes and one uncompared entry, even if the fork also committed in the target.
- Fix: record a failure per point, as `OriginError` already does, and compare the points that were read.
- Evidence: `gitmark.go`, `Take`; `internal/gitrepo/treereads.go:654`; `internal/shuttleengine/forktarget.go`, `compare`.

**F4. MEDIUM, design, `internal/burlerengine/forkcommands.go`, `placementOf`.** Any directory with a `.scratch` element counts as a throwaway repository, even when no repository was made there.
- `cd .scratch && git push origin HEAD` gives the directory `.scratch`, so the push passes with no violation and no warning. `git -C .scratch/typo push` does the same.
- Git searches upward from there. In this worktree `.scratch` links into the records worktree, so the push leaves from the records repository. Where `.scratch` is a plain directory, it leaves from the target.
- `mayWriteTargetRefs` has the same hole: `git -C .scratch branch probe` is not attributed.
- Fix: exclude `.scratch` itself, and give an unrecorded directory below it `placedUnknown`, which warns.
- Evidence: `forkcommands.go`, `placementOf` and `judgePush`; the `.scratch` link in the directory listing.

**F5. MEDIUM, design, `internal/burlerengine/forkcommands.go`, `readForkCommands` and `commandWords`.** A push that is not the segment's first command passes with neither a violation nor a warning.
- `timeout 60 git push origin main`, `env X=1 git push`, `sudo git push`, `bash -c 'git push'` and `echo $(git push)` all have another first word, so no case matches.
- The Idea asks for a warning on a command there that the audit cannot place. `doc.go` says a push from a repository that is no throwaway one is a hard error.
- The old reader missed these too, but the push check is now the only guard on every ref on origin except the task branch.
- `shellCommandWrappers` in the same package already lists most of these wrappers.
- Fix: note a segment that holds `git` and then `push` behind a wrapper or an opening parenthesis as unplaced.
- Evidence: `forkcommands.go`, `readForkCommands`; `shellwords.go`, `shellCommandWrappers`.

**F6. MEDIUM, design, `internal/burlerengine/forkcommands.go`, with `splitShellSegments`.** Text that is only data can still halt a round.
- When a here-document's body cannot be ruled out as shell code, every body line is read as a command.
- `cat > .scratch/n.md <<EOF`, then a line with a backquote, then the line `git push origin main`, gives a push at `.`. That is `placedOutside`, a hard error.
- The audit does not know that this push ran, and the Idea wants a warning for what it cannot place.
- Fix: mark pushes read from a body as unplaced. The new "here-document … outside" test rows that pin the hard error would change with it.
- Evidence: `shellwords.go`, `splitShellSegments` and `endOfHereDocumentBodies`; `forkcommands.go`, `judgePush`.

**F7. LOW, design, `internal/burlerengine/forkcommands.go`, `judgePush`.** The network warning looks only at the destination word, so a named remote escapes it.
- `git clone https://host/r.git .scratch/c; git -C .scratch/c push origin HEAD` pushes to the network, but `origin` holds no colon, so nothing is noted.
- `doc.go` says a push from a throwaway repository to a network location is a warning.
- Fix: warn when the destination is a remote name or missing, or narrow the claim in `doc.go`.
- Evidence: `forkcommands.go`, `judgePush` and `isNetworkLocation`; `internal/burlerengine/doc.go`, fork discipline section.

**F8. LOW, design, `internal/burlerengine/cluster.go`, `wayForward`.** The error can say "no target change was found" when a change was found.
- If a fork made a nested spawn and a shared branch also changed without attribution, `changed` is empty and `compared` is true. The operator is then told to resume, and the ref change is not mentioned.
- Fix: include the unattributed ref changes in the way forward.
- Evidence: `cluster.go`, `judgeTarget`, `wayForward` and `judgeForks`.

**F9. LOW, design, `internal/burlerengine/forkcommands.go`, `readForkCommands`.** A `cd` inside a group leaks out of it when it is not the group's first command.
- `grouped` is set only for the segment that carries the opening parenthesis.
- `(mkdir -p .scratch/r; cd .scratch/r; git init); git push origin main` leaves the directory at `.scratch/r`, so the last push, which runs in the target, passes silently.
- Fix: track open groups across segments, or make the directory unknown after any `cd` in a command that holds a group.
- Evidence: `forkcommands.go`, `readForkCommands` and `commandWords`.

**F10. LOW, design, `internal/burlerengine/cluster.go`, `judgeForks`, and `internal/shedadapters/burlerfix.go`, `fixedExit`.** Warnings are lost when the round does not end cleanly.
- `judgeForks` returns nil warnings with every violation.
- `fixedExit` returns on an exhausted gate before `mergeRoundUsage`, so `fix_warnings` is not written.
- `acceptReview` drops the warnings when the review file does not parse.
- Fix: return the warnings beside the violation, and merge them on the gate-failed path.
- Evidence: `cluster.go`, `judgeForks`; `burlerfix.go`, `fixedExit`; `handoff.go`, `acceptReview`.

**F11. LOW, design, `internal/burlerengine/review.go` (`ProbeReview`, `ResumeReview`) and `fix.go` (`ProbeFix`, `ResumeFix`).** The probed and resumed tables carry no `ForkTargetDir`.
- An attached run therefore has a spec without it. If that run is relaunched for a re-prompt, `Prepare` rewrites `settings.json` without the fork-target hook, and any fork spawned after that is unmarked.
- The result is the "not recorded" warning, not a wrong verdict.
- The `SeatTables` comment "The fix table is the one ProbeFix builds" is also no longer true.
- Fix: apply `withForkTarget` inside `probeTable` and wherever `fixTable` is built.
- Evidence: `review.go`, `ProbeReview`, `ResumeReview` and `SeatTables`; `fix.go`, `ProbeFix` and `ResumeFix`; `internal/shuttleengine/relaunch.go:64`.

**F12. LOW, design, `internal/shuttleengine/forktarget.go`, `compareForkTarget`.** A review whose fork end was not marked can halt on the reviewer's own lens reports.
- Only `OutputFiles` and `.scratch` are left out. The reviewer also writes `<review stem>.lens-<lens>.md` beside the review, after the forks.
- Under an ignored `_lym` this does no harm. A review path in an unignored part of the repository, as in the cluster smoke tests, turns those files into "the working tree changed", which counts against the forks.
- The end stays unmarked when `await-forks` fails or answers `ready: false` five times, which the wait instruction allows for.
- Fix: leave out the lens reports of the output files too.
- Evidence: `forktarget.go`, `compareForkTarget`; `internal/lensreport/lensreport.go:20-35`; `contracts/stencils/engine/claude/fork-wait.md`.

## Tool calls

1. Ran git in throwaway repositories, to see how a removed worktree's branch is listed and how `git add -A` treats an empty nested repository. My context held no evidence of either.
2. Read `branchCheckoutsInProcess`, searched for the lens report path and read `DefaultAwaitCap`. My context had the callers but not these definitions.

I created `.scratch/gitcheck-code-correctness` (with a nested `probe`) and its worktree `.scratch/gitcheck-code-correctness-2`. All are removed.
