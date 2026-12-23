```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens on round 2 of the discussion pair for `script-entries`.

**Pairs checked**
- D1 × D5 (status writes, settling): held. Only the dobby writes `running`, `failed` and `done`.
- D1 × D6 (hand release, stamp): held.
- D2 × D4 (config read again at step 5): held for `command`, the timeout and a script that is gone. Broken for `operator_release`; see finding 1.
- D3 × D4 (start conditions, re-check after the lock wait): broken; see finding 1.
- D3 × D6 (stamp checked at the start only): broken; see finding 1.
- D3 × D6/D7 (board rewrites of `depends_on` and `holds` at a merge): broken; see finding 2.
- D3 × D7 (hold edge, front edge, cycle check, beam members): held. A hold on a member of a beam that the action waits on is a cycle through the beam's members, so it is refused.
- D3 × D9 (a `done` action stays 7 days, edges only while not `done`): held.
- D3 × D5 (one running action, `replaces_lym` wait): held. The 30-minute limit frees the next action.
- D4 × D5 (outcome, claim, "not started", late claim): held. The run id check stops a runner that claims late.
- D4 × D7 (parent lock, hold read under the lock): held.
- D4 × D10 (stop mark, lock waits): broken in a narrow window; see finding 3.
- D4 × D11 (land lock, `landing.deploy`): held.
- D5 × D6 (settling write, stamp, "not started" keeps the release): held.
- D5 × D9 (settling a running entry, removal and rename refused): held.
- D5 × D10 (outcome against stop mark, takeover by another machine): held.
- D6 × D9 (stamp cleared by edits; running and `done` refuse edits): held for local writes.
- D7 × D9 (a slug cannot leave `holds` while the action runs, but stop works): held.
- D7 × D10 (a stopped action keeps its holds): held, as D7 says.
- D8 × D5, D6, D10 (one line per outcome, operator release text): held.
- D2 × D12 (row id `set-action-script`): held.

**Criteria and constraints**
- Held:
  - D3's cycle rows.
  - D4's pause and front-task case.
  - D5's settling rows.
  - D6's rows.
  - D9's prune criterion. It can only be met while the runner still waits for the land lock, since the `Land` row prunes under that lock.
  - D10's row for a claimed runner.
  - The lock-order constraint.
- Not covered: D7's criterion tests a renamed held task but no merged one; see finding 2.

**Findings**

1. MEDIUM, design, `_lym/discussion/decision-record.md:125` (D4 step 5, with D3 lines 78-83 and D6 line 213)
   - Summary: the runner re-reads only some of the start conditions after an unlimited lock wait, so the script can run without the operator's release or on a machine that no longer owns the prime.
   - Case A: the dobby starts an unstamped action while `operator_release` is off, and the runner queues behind landings. The operator then turns `operator_release` on. Step 5 reads the settings again, but the record gives no outcome for this one, and D6 puts the stamp check only at the dobby's start. The script runs, against D6's "so a setting turned on later also counts".
   - Case B: the machine sleeps during the wait, and another machine adopts the prime. D5 settles the run there as `failed`, and it can be released again. On wake, the old runner passes step 5 if its local board is stale. Step 5 checks neither the owner nor an owed catch-up, both D3 conditions. The script then runs on two machines.
   - Fix: at step 5, also check the stamp against the entry's script when `operator_release` is on, and check that this machine still owns the prime with no catch-up owed. Name the outcome of each.
   - Evidence:
     - `internal/battenshed/land.go:413-416`: the land lock is polled with no limit.
     - `internal/parentlock/acquire.go`, `Acquire`: the queue wait has no limit.
     - `pattern/PATTERN-owner-machine.md`, "Catch-up after an absence".

2. MEDIUM, design, `_lym/discussion/decision-record.md:89` and `:237` (D3's bound, D7, also D6 line 217)
   - Summary: a merge drops a removed slug from `depends_on` and does not point it at the kept entry, so D3's bound is false and D7's hold ends in silence.
   - `MergeTasks` calls `removeEntry(slug, slug != slugStr)`, which strips the slug from every `depends_on`. Only `order` is rewritten to the kept slug.
   - D3 says an awaited entry merged into one under a beam "counts as met once it lands there". In fact the wait ends at the merge, and the action can start before that work has landed anywhere.
   - D7 has a merge treat `holds` as `depends_on`. Merging a held draft or queued task T into U therefore removes the hold, and U lands T's work before the action.
   - D6 exempts these rewrites, so an operator-stamped action stays released through both.
   - Fix: decide that a merge puts the kept slug in place of the removed one in an action's `depends_on` and `holds`, or state the loss as the bound and correct D3's sentence. Add a merged case beside the renamed one in D7's rows.
   - Evidence:
     - `internal/boardengine/store.go`: `MergeTasks`, the loop calling `s.removeEntry(slug, slug != slugStr)`; `removeEntry` from line 592.
     - `internal/boardengine/merge.go`: `mergeOrders`, the only redirect.

3. LOW, design, `_lym/discussion/decision-record.md:136` (D4) with `:170` (D5) and `:291` (D10)
   - Summary: a stop that lands before the runner is registered, or on Windows before it holds its job, ends nothing, and the runner goes on waiting without reading the mark.
   - D10 writes the mark and then ends what is registered. In that window there is nothing to end.
   - The runner reads the mark only before step 7 and before it writes an outcome. It therefore waits without a limit for the land lock, and then for the parent lock with the land lock held.
   - D5 settles nothing for a mark with a live runner, so the action stays `running` for that whole time. No script runs, since the read before step 7 catches the mark.
   - Fix: let every wait of steps 2 to 4 end on the stop mark, as it already ends on a pause.
   - Evidence:
     - `internal/runproc/end.go`, `end`: it breaks when no record is listed.
     - `internal/proc/namedjob_windows.go`, `terminateNamedJobPlatform`: it returns false when the job does not exist.
     - `internal/gatecli/detachfront.go:174-181` and `:889`: in the model the record cites, the start comes before the registration.

**Tool calls**
- `internal/boardengine/merge.go`, with a grep of the board docs for merge: my context showed `MergeTasks` strip the slug, but not whether another helper redirects `depends_on`.
- `internal/boardengine/replay.go:540-720`, with a grep for the run lock: my context held only the file's head, and I needed to see how a replay treats a running entry. No finding rests on it.

I created no throwaway repository.
