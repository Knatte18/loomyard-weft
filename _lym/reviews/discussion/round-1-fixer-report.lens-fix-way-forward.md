```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward the fix introduced (lens fix-way-forward). Six findings, none BLOCKING.

1. **MEDIUM: D16 step 2**, "It aborts such a merge first and starts again; until then `next` refuses and names `refresh`."
   - Summary: a crash after the merge commit but before fabric drops its merge record leaves `refresh` with no way on.
   - Evidence: `MergeAbort` "refuses with a *MergeGuardError carrying the conclude-landed reason" (`internal/fabricengine/mergelifecycle.go`). `internal/fabriccore/mergeflow.go:689-690` returns that stop, and `internal/fabriccore/merge.go:234` says "The record learns of a conclude commit only after it has landed."
   - Result: `next` names `refresh`, and `refresh` cannot abort. The text needs the second case: when the conclude has landed, `refresh` finishes it (as `MergeContinue` does for a resumed merge) instead of aborting.

2. **MEDIUM: D17**, "the way forward is to leave out or redo the other areas that block wrote in within the same call or before it."
   - Summary: neither half of this way forward can be carried out as written.
   - Evidence: `finish --leave-out <area>` takes one area, so no call can name the others. Running `redo` on only the other areas first is refused by D13: "`redo` refuses to put back some of those areas without the others".
   - What works: one `redo` naming all the areas, the left-out one included, followed by `--leave-out`. Alternatively, `--leave-out` takes several areas.

3. **MEDIUM: D8**, "`start` and `set` therefore refuse a kind's skill whose plugin that session does not have on" and its two ways forward.
   - Summary: from `start`'s refusal, neither named way is reachable as stated.
   - Evidence: the second way applies "before the task starts", but `start` runs inside the started task. The first needs the kind's skills changed, but `lym rewrite set` changes the settings file that only `start` creates (D5).
   - The refusal must name something usable at that point, such as the worktree's `rewrite` config or a skills argument to `start`.

4. **MEDIUM: D17**, "every approved rename is settled", with D10's "or it leaves the area out (D17)".
   - Summary: a rename block that stays stuck blocks `finish` for good if `reopen` does not help.
   - Evidence: a rename block may write any file in scope and runs after the last wave, so leaving out one area does not remove it. `finish` also requires "every block is settled or left out". No step withdraws an approved rename or drops its block, and `raise --answer` is not said to replace an earlier answer. A stuck repair block from a red gate has the same problem.

5. **LOW: D14 and D17**, "a green gate is recorded at `HEAD`".
   - Summary: `wave --green` is defined only for a wave whose areas are settled or for the text campaign's one gate. The gate after the renames, or after a `--leave-out` commit, belongs to no wave.
   - Evidence: D14 says only that `wave --green` "also records the commit the gate ran on". One clause saying it may be run again at any `HEAD` with no worker running would close this.

6. **LOW: the D8, D9 criterion**, "a build of the change runs in that hub alone."
   - Summary: the criterion does not say how the coordinator session in `lyt` comes to call that build, so its `lym rewrite` calls could reach the installed binary, which lacks the verbs.
   - Evidence: `docs/sandbox-howto.md:26` says the suite prepends `.dev-bin` to the agent's PATH, but this trial starts from the board and not through a suite. I did not check how `lyt` picks its binary.

Checked and sound:
- `settle`'s refusal while a worker runs, and `--ended`
- `reopen` on area blocks
- `lead` after a report
- the first step after a pause
- `repair`'s refusal naming the holder
- the pilot's wave exemption
- re-approval after a lapse
- the fallback for an empty `rename_tools`
- both lint rules' ways forward

Calls made:
- One grep of `internal/fabriccore/merge*.go` and fabric's merge guard files for how an abort treats a landed conclude. My context held only `MergeAbort`'s doc comment, not the rule behind it.

No throwaway repository was created.
