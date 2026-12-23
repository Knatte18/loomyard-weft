```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens, checking the record's decisions against each other, then its criteria and constraints.

**Pairs checked**

- D1/D5 (hand status writes, lym's own settling write): held
- D1/D6 (which releases are allowed, retry of a failed action): held for draft, failed and empty; **broken** for `done` (F2)
- D1/D9 (existing park rule, running lock): held; a park during a run takes effect only after "not started"
- D2/D3 (script gone from config): held; it settles failed
- D2/D6 (`operator_release` turned on later): **broken** in one path (F5)
- D2/D7 (`holds_landings` turned off later): held; existing slugs stay
- D3/D4 (start conditions, rechecks in the runner): held; step 5 rechecks only status and run id, and the locks still order the work
- D3/D5 (one running action, "not started", restart by the next dobby): held; the release stamp survives and the new run id fences the old runner
- D3/D7 (front-task start condition, holds, cycle check): **broken** (F3)
- D4/D5 (step 5, one-minute claim, dead runner): held; the gap between a runner's death and the tick is a stated bound
- D4/D7 (lock order, hold wait, second read): held; a held run waits with no lock
- D4/D10 (runner records an outcome, stop kills it): **broken** (F4)
- D5/D7 (held run, re-exec wait): held; the pass yields
- D5/D9 (`running` kept after the locks are free, running lock on fields): **broken** (F1)
- D5/D10 (stop while a `replaces_lym` success waits for the re-exec): held; refused by the recorded outcome
- D6/D7 (`holds` edits, the stamp): held on open entries
- D6/D8 (return to draft, one line per episode): held
- D6/D9 (board-made rewrites, running lock, 7 days of `done`): **broken** (F1, F2)
- D7/D9 (rename or removal of a held task while the action runs): **broken** (F1)
- D8/D5 (relay lines, settling): held
- D11/D4 (`landing.deploy`, land lock): held; the `lym adopt root` exception is stated
- Constraint on lock order against D4 and D7: held
- Constraint on hub pause and hibernate against D4: held
- Constraint on `tools/deploy` against D4 step 3: **broken** (F6)
- Constraints on old builds and plain-word statuses against D5 and D7: held
- Acceptance criteria: D6 and D9 are touched by F1 and F2, D10 by F4; the others are consistent with their decisions

**Findings**

**F1. MEDIUM, consistency. D9 (line 237) against D6 (line 178) and D7 (line 192).**
- Summary: the lock on a running action's `depends_on` and `holds` has no exception for the board's own rewrites.
- D9 says that while an action runs, the board refuses "any change of `script`, `depends_on` or `holds`". D7 says a prune, removal, merge or rename rewrites `holds` as it does `depends_on`. D6 exempts these rewrites from the stamp rule only.
- This is the normal path. An action starts once its dependency is `done`, and that dependency's `Land` row then prunes the board. The prune strips the done slug from the running action's `depends_on`.
- Read literally, D9 refuses that prune. The other reading lets it through, and the record does not choose. Renaming or removing a held task during the run has the same conflict.
- Fix: say in D9 that slugs the board strips or rewrites by itself pass the running lock, and add this to the D9 criterion.
- Evidence: `internal/boardengine/store.go:846-887` (`Prune` rewrites every kept entry's `depends_on`), `internal/battenshed/land.go` (`Land` ends in `PruneBoard`).

**F2. MEDIUM, design. D6 (line 177) against D1 (line 46) and D9 (line 235).**
- Summary: an orch's edit of a done action turns it back into a draft.
- D6 makes any stamped entry a draft when a session other than the operator's changes `script`, `depends_on` or `holds`. D9 keeps a done action on the board for 7 days and locks these fields only while it is `running`.
- Within those 7 days, such an edit un-does the action. Entries that wait on it are unmet again, its holds stand again, and a release runs the script a second time. D1 allows no such move by a status write.
- Fix: refuse changes to these three fields on a `done` action, or limit the stamp rule to entries that are not done. Name the case in the D6 or D9 criterion.
- Evidence: decision-record.md lines 46, 177, 235 and 237.

**F3. MEDIUM, design. D3 (lines 79, 88-90) against D7 (lines 190, 207).**
- Summary: an open front task that waits on an action, or on a task the action holds, deadlocks with it, and the cycle check does not see it.
- D3 starts no action while a front task is open in the prime. D7 therefore refuses a front task in `holds`, but only that direct case is covered.
- A front task's `depends_on` can be edited; only its `front`, `on_land`, project, kind and slug are fixed. A front task counts as open whenever its status is empty or a run status, whether or not its waits are met.
- If front task F depends on action A, A waits for F to close and F waits for A. If F depends on task H, which A holds, the same circle runs through H.
- Neither circle is made only of `depends_on` and `holds` edges, so the check D3 describes accepts both.
- Fix: count "an action waits for every front task of the prime" as an edge in the cycle check, or let only a front task whose waits are met block an action.
- Evidence: `internal/boardengine/front.go:25-51`, `internal/fronttask/fronttask.go:140-143`, `internal/dobbyengine/starts.go:83`.

**F4. MEDIUM, design. D10 (line 243) against D5 (lines 142, 146).**
- Summary: a runner that records an outcome after the stop mark is written overrides the operator's stop.
- D10 writes the mark and then ends the runner, while D5 lets a recorded outcome win over the mark. The runner is alive between the two and may still write.
- If it sees a hub pause then, it records "not started". The dobby puts the action back to released, and it starts again after the pause, although the operator stopped it.
- If the script's group dies before the runner does, the runner can record an exit-code failure. The entry then lacks the caller that the D10 criterion requires.
- A runner that had not claimed its run when the stop came has no process to end. Step 5 checks only the entry, so it can start the script before the dobby settles the mark.
- Fix: let the stop mark win over every outcome except a success, and have the runner read the mark right before step 7.
- Evidence: decision-record.md lines 107, 114-115, 142, 146, 243 and 315. I did not test the signal order.

**F5. LOW, design. D6 (lines 174-177) against D2 (line 61).**
- Summary: a stale operator stamp survives a later release by an orch.
- D6 says the dobby's stamp check makes "a setting turned on later" count. The record clears the stamp only when a non-operator changes `script`, `depends_on` or `holds`.
- Path: the operator releases an action whose script has `operator_release` off, and it fails. The orch releases it again, which is allowed. The operator turns the setting on before the start. The dobby finds the first stamp and starts a release the operator never gave.
- Fix: say that each release replaces the stamp, so a release by anyone else clears it.
- Evidence: decision-record.md lines 171-177 and 180.

**F6. MEDIUM, consistency. Constraints (line 278) against D4 step 3 (line 105).**
- Summary: step 3 does not prevent the dirty tree that `tools/deploy` refuses.
- The constraint says steps 3 and 4 prevent both of the tool's refusals. Step 3 waits only for the prime's tracked files to be clean, but `tools/deploy` refuses any `git status --porcelain` output, untracked files included.
- An untracked file in the prime therefore passes step 3, and the first-use deploy fails after both locks were taken.
- Fix: correct the constraint to say that an untracked file still fails the deploy, or have step 3 cover untracked files.
- Evidence: `tools/deploy/main.go` (its clean-tree check), decision-record.md lines 105 and 278. I read the tool before the compaction, so I give no line number.

**Tool calls (6)**

1. Read decision-record.md: compaction had dropped its text from my context.
2. Grep of instruction-1-explore.md for severity and class rules: their wording was dropped too.
3. Grep for uses of `Front`: whether an existing task can become a front task was not in the manifest.
4. Grep for signal handlers and for pause handling in the gate: needed for D4/D10 and the hub-pause constraint. The gate half named a missing directory and showed nothing useful.
5. Read `front.go` and part of `fronttask.go`: which fields of a front task are fixed was not in the manifest.
6. Read `Prune`, `checkParkChanges`, the start of `MergeTasks` and the gate's pause mentions: the exact rewrite of `depends_on` was dropped by compaction. No hub-pause check showed in the gate files I searched.

I created no throwaway repository.
