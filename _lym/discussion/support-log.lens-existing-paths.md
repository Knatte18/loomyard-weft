```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens. I traced the code paths that already write, reset or read the state the record's decisions rely on.

**Findings**

1. **BLOCKING, D4/D15: running `lym rewrite lead <area>` again while the old lead's pane still lives starts a second lead on that area.**
   - The launcher is a Bash child of the coordinator. `samplerSession` stops the coordinator on a pause, a dirty done flag or any halt verdict. If that kills `lym rewrite lead`, the lead's pane can outlive its waiter.
   - `resumableAfterInterruption` treats a running run with no waiter as resumable. `checkResume` then refuses with `SessionHeldError`, because a live process holds the session. `resumeInterrupted` logs this and "the start runs a fresh one".
   - D15's release rule only fires when the claiming process is gone. Both leads would work the area, and nothing in the record forbids it.
   - Fix: record the lead's strand per area. `lead` then reattaches to a live lead, or stops it before releasing its claims.

2. **MEDIUM, D4/D13/D15: an area's second lead can be refused, or can resume the wrong session.**
   - `lym shuttle run` refuses an output file that already exists. After `redo <area>`, the first lead's output file is still there. The record names no output file for a lead and no rule for a repeat.
   - After a died lead followed by a `redo`, a start with the same role and outputs resumes the old session. Its prompt opens "The files it wrote are still in the worktree", which is false after the restore.
   - Fix: key the lead's role and output file on area and attempt. Keep the key for a continuation and change it on `redo`.

3. **MEDIUM, D8: the lead's skill check misreads a resumed lead.**
   - `resumeInterrupted` sets `SkipSkillLoadTurn = true`, so the resumed run has no load turn to confirm.
   - "Stops a lead whose own skill load is not confirmed" would stop every resumed lead, which contradicts D15's "continues the area".
   - Fix: judge the load over the session's whole transcript.

4. **MEDIUM, D10/D18: `settle` lints against an unnamed base, and the gate lints the merge base.**
   - `commentlint.Lint` uses `HEAD` when no base is given. The `comments` step in `lym gate test` uses the branch base (`branchLintBase`).
   - In the text campaign a file settles twice, so `HEAD` already holds the first pass. After a `redo` or `refresh` the two bases differ again. A block can settle clean and still fail a later gate that runs the lint, on "new or grown" and on wrapped breaks.
   - Fix: name the merge base with the parent as `settle`'s lint base.

5. **MEDIUM, D15: "They are run records and do not land on the parent branch" has no mechanism behind it.**
   - `StructuralCommittedDirs` makes all of `_lym` durable and tracked, and `StatusCommitPathspec` stages a fixed list without a rewrite directory.
   - `strayLymStop` guards only the code side. I did not find the path that keeps a run's records off the parent's records branch.
   - Fix: state which existing mechanism excludes the directory, with its evidence, or add it to that mechanism.

6. **MEDIUM, D10/D17: an edited file outside any claim makes the row undo a done flag.**
   - `judgeDone` stops the session first, then clears the flag on a dirty checkout and restarts the coordinator. That stop also hits any lead launcher or checker still running under it.
   - D17's `finish` checks for dirty files but not for live leads, checkers or claims.
   - Fix: `finish` also refuses while a claim or a lead is live.

7. **LOW, D8: two texts still give a lead's subagents another effort and other skills.**
   - Besides the effort sentence, `subagentEffortText` tells the session that a subagent that writes loads every fitting skill of the session. A lead holds the union of all kinds' skills, so this can pull extra skills into a Haiku block and spoil D9's start context.
   - `CLAUDE_CODE_SUBAGENT_EFFORT` stays as a fallback; `settle` catches a wrong effort.
   - Fix: replace the skills sentence too, not only the effort sentence. The coordinator needs the same for pilot workers and checkers, since its launch is the ordinary sampler launch.

8. **LOW, D4: the shuttle run deadline defaults to 30 minutes.**
   - The constraint says the deadline is "long enough for a whole area" but gives no value or setting. A timed-out run is not resumable (`resumableAfterInterruption` excludes it), so the area restarts with a fresh lead.
   - Fix: make it a setting with a default.

**Paths traced**

- D2 board filing through `UpsertTask`, draft rule, task guard: survives.
- D2 `run_settings` applied to the worktree's local layer: survives. An existing override file wins, as today.
- D4 shuttle run, pause and usage-limit relaunch in the same run: survives.
- D4 rerun after a lost waiter: breaks (1).
- D4 rerun after `redo`: breaks (2).
- D5 settings against config reconcile and landing: survives, since only the rewrite's own file is read after `start`.
- D8 transcript reads after an account switch: survives, as `CarryTranscript` copies the session directory and known config directories are searched.
- D8 resumed lead's skill check: breaks (3).
- D8 standing subagent passage: partly breaks (7).
- D10 commit by path beside other dirty files: survives; `CommitPaths` leaves other staged paths alone.
- D10 new files in the code campaign: survives only if staged first, as `StageAndCommit` does.
- D10 lint base against the gate's: breaks (4).
- D15 status commits and the pusher: survives, since the rewrite commits its own directory.
- D15 records at landing: not shown (5).
- D16 `merge-in` on a clean worktree: survives.
- D17 `sampler-done` and `judgeDone`: the refusal holds; live children do not survive (6).
- D18/D19 lint callers (card gate, verify gate, CLI): survive with new findings; the darn, webster and fixer texts still point at the same verb.

**Tool calls**

1. `crashresume.go`: how a second start of the same role behaves; my context had only a summary.
2. Structural directories and run-record names: whether `_lym/rewrite/` is excluded anywhere.
3. `samplersession.go` and the status commit pathspec: what stops or restarts the coordinator, and what is staged.
4. Lint callers and `gitrepo` commits: the bases in use and commit-by-path behavior.
5. Predecessor uses and `_lym` in landing: links for findings 1, 2 and 5.
6. `carryover.go` and `integrateweft.go`: how the predecessor is matched, and whether records are dropped at landing.
