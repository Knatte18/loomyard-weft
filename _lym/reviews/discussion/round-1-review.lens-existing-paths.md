```yaml
lens: existing-paths
outcome: reported
```

Task: trace the existing code paths that write, reset or read what each decision changes. No throwaway repository was created.

**Paths traced**
- **D2, board task guard** (`taskguard.go` `checkTaskCreation`): survives. The strand name makes it refuse a run agent.
- **D5, Seed-Child and reconcile rewriting the worktree config layers:** survives. `start` copies the values out.
- **D8, shuttle's skill load** (skips an unloaded skill with only a warning, `shuttlecli/run.go` header): survives. `lead` re-checks and stops.
- **D8, the standing subagent passage in the coordinator's launch** (`subagents.go:79-101`): conflicts. See finding 7.
- **D10, `Fabric.Commit` and `CommitWithTrailers`:** breaks as the carrier of the code commit's trailer. See finding 5.
- **D4/D10, the edit-loop watch** (`editloop.go`): survives. Edits that make progress never count.
- **D4/D15, `StopStrand` with a racing Wait:** survives. Either outcome is terminal.
- **D4/D15, account relaunch of a lead** (`accountrelaunch.go`, resumes the session in a new process): survives. The dead process releases the claims.
- **D4/D15, step stops** (`stepstop.go`): leave a run with no step tie alone. I did not check whether a lead's runner gets a tie.
- **D15, crash resume by output-file set** (`crashresume.go:104-115`): survives while the lead's report is absent.
- **D15/D16, the start check on output files** (`spec.go:236`, `:269`): breaks after a lead has reported. See finding 1.
- **D4/D15, a covered pause in the sampler row** (`samplersession.go` `wake`, `stopLive`): not handled. See finding 3.
- **D16, `MergeIn`:** breaks on a clean merge. See finding 2.
- **D17, `sampler-done` and the row's dirty check:** survives. State under `_lym` is outside the code checkout's dirty paths.
- **D17, Finalize's own parent merge after `finish`:** survives as a risk the record states.
- **D10/D17, the row-end format step** (`loomcli/formatstep.go`): open. See finding 6.
- **D18/D19, the gate's comment lint** (`verifygate.go`, `failurereport.go` `runLints`): runs the new rules, but breaks on split files and in its messages. See findings 4 and 8.

**Findings**

1. **MEDIUM, design. D15/D16: `lead` is refused on an area that `refresh` reopened.**
   - The lead's output file is named by area and attempt. Only `redo` raises the attempt; "A continuation keeps the attempt".
   - `refresh` makes blocks pending again in areas whose lead has already written its report and ended. A new `lead <area>` then names an output file that exists, and shuttle rejects the spec.
   - The same happens when a lead reports while a block is stuck or pending.
   - The way out left is `redo`, which discards the whole area.
   - Fix: raise the attempt whenever an area gets a new lead after a finished one.
   - Evidence: `internal/shuttleengine/spec.go:29`, `:236`, `:269`; decision record D15 and D16.

2. **MEDIUM, design. D16: the merge that `lym fabric merge-in` uses commits a clean merge at once.**
   - D16 needs the parent's version of every campaign file "conflicted or not", and a merge commit that names the reopened blocks.
   - `MergeIn` passes empty `MergeOptions`, so it takes no message. It returns `Committed` when nothing conflicts, and only a conflict leaves the pair mid-merge.
   - On a clean merge, git's combined text is therefore committed before `refresh` can substitute the parent's files or name blocks. A crash at that point leaves mixed files that still count as settled under D15.
   - Fix: state a merge that stops before its commit, or a follow-up commit with its crash rule.
   - Evidence: `internal/fabricengine/merge.go`, `MergeIn` and the result built in `runMerge`.

3. **MEDIUM, design. D4/D15: a pause ends the coordinator and its `lead` calls, and the record does not mention pauses.**
   - On a covered pause the Sampler-Session row stops the coordinator's strand and later resumes the session.
   - Per D15, its `lym rewrite lead` calls die with it while the leads' panes live on. Shuttle only logs such a run: its "agent may still be working with no process acting on its turn ends".
   - After the resume the coordinator gets no completion message for those leads. No decision tells it to run `lead` again for each open area.
   - Doing so stops every live lead and its workers, up to 120.
   - Fix: state what a pause does to leads, and the coordinator's first step after a resume.
   - Evidence: `internal/loomshed/samplersession.go`, `wake` (from line 402) and `stopLive`; `internal/shuttleengine/activity.go`, `noteWaiterlessRun`.

4. **MEDIUM, design. D18/D19: moving code to another file makes its old comments "new".**
   - The lint compares each file with its own base side. A file split out of another has no base text, because only a detected rename keeps one.
   - Every long block and every qualified package name moved in an ordinary split becomes a blocking finding in any Go run. The code campaign can hit it too.
   - D18 exempts a block unchanged "in the base", which for a new file is empty.
   - `PATTERN-file-length` caps files at 1000 lines, so splits are ordinary work.
   - Fix: match unchanged blocks and lines against the base text of all changed files, or state the bound.
   - Evidence: `internal/commentlint/diff.go`, `parseNameStatus` case `A` and `readChange`; `internal/commentlint/linelength.go`, `findNewLongLines`.

5. **LOW, design. D10/D15: fabric's trailer commit puts no trailer on the code commit.**
   - `CommitWithTrailers` writes trailers on the records commit, and "the warp commit has none". Its allowed-empty commit is also on the records side.
   - D10 and D15 need both on the code branch, since a block counts as settled by that trailer.
   - The record should say this is a new fabric operation, not the existing one.
   - Evidence: `internal/fabricengine/commit.go:59-62`; `internal/fabriccore/commit.go:147-163`.

6. **LOW, design, not fully verified. D10/D17: a format step after `finish` could change code in a text campaign.**
   - `settle` leaves files alone that were not clean under the formatter. The format step rewrites and commits every file the branch changed since the merge base once a wrapped row is Done.
   - If the Sampler-Session row is wrapped, whitespace changes land after the text proof has passed, and nothing re-runs that proof.
   - I saw the wrapper and its wiring, but not which rows use it. A search for the callers of the wrapper in `internal/shedrecipe/entries_format.go` settles it.
   - Evidence: `internal/loomshed/formatstep.go:29`; `internal/loomcli/wiring.go:910`; `internal/sourceformat/doc.go`, "The format step".

7. **LOW, design. D8: the coordinator keeps the standing effort sentence that a lead's launch replaces.**
   - The coordinator's system prompt still gives each subagent an effort by model from `agents.yaml`. D8 has only the spec text say otherwise.
   - For a kind set to another effort, the two instructions conflict. Following the standing one gets a pilot or repair block rejected at `settle`.
   - Fix: say that the spec overrides the standing sentence by name.
   - Evidence: `internal/shuttleengine/claudeengine/subagents.go:79-101`; `internal/samplerengine/spec.go`, `SessionSpec`.

8. **LOW, consistency. D18/D19: the lint's readers describe every finding as a wrap or a long line.**
   - The verify gate tells the fixer to break wrapped comments and split long lines. The verb's error reads "comment lines wrap at a fixed column or run past the line-length limit".
   - For a long block or a named package, that is the wrong way forward.
   - Fix: have the decision say these messages name the way forward for each rule.
   - Evidence: `internal/loomshed/verifygate.go:383-387`; `internal/loomcli/lintcomments.go`, the `ErrFields` call.

**Tool calls**
1. `loomcli/formatstep.go` and its users: the manifest held only the `sourceformat` package doc.
2. `shuttleengine/editloop.go`: this watch over subagent edits was not in the manifest.
3. `spec.go` and `crashresume.go` matches, `activity.go`, `stepstop.go`: needed for the output-file refusal and for runs whose waiter is gone.
4. Pause callers, with the hibernate and pause record package docs: the manifest held only the sampler row's side of a pause.
5. `fabriccore/merge.go` and the trailer sites: the rules behind the fabric verbs were not in the manifest.
6. `loomcli/commitrecords.go` and `fabricengine/landing.go`: needed for who commits and reads a run's records.
