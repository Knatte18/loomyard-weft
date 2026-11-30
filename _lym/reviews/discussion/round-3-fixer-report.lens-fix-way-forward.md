```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: checking that every refusal, next step, row and test the fix introduced can be carried out and makes progress.

**1. MEDIUM. The chase line for a batten run's own halt names verbs that cannot settle it.**
- **Changed text:** D5's new paragraph on runs whose batten status is `blocked` or `failed`, and the D5 acceptance row for "a batten run blocked at Land … is chased".
- **Problem:** D9 gives D5 stalls one action: settle by `lym loom resume`, a `goto` or a circling verb. The fix routes batten-row halts (Worktree-Create, Land, Worktree-Teardown) into D5 but leaves that action unchanged. A batten halt is settled from the prime with `lym batten run <slug>` or `lym batten goto`. `lym loom resume` resumes the task pair from the task worktree, and a circling verb answers a child's escalation. So the orch is chased with steps that do not reach the halt.
- **Evidence:** `internal/battencli/cli.go:342` (`run`) and `:444` (`goto`) are batten's own verbs. `internal/loomcli/resume.go:229` and `:282` show that `lym loom resume` acts on the child and sends batten-side recovery to `lym batten run <slug>` from the prime.

**2. MEDIUM. Most of the new intake-strand refusals name a way forward that cannot do what was refused.**
- **Changed text:** D15: "Every other refusal names `lym board intake` as the way forward." This now covers a status change, a removal, a rename, a prune and a merge.
- **Problem:** The `lym board intake` verbs are list, start, import and close. None of them removes, re-statuses, renames or prunes an entry. An agent that follows this way forward gets nowhere. The refusal should name what the agent can do instead, such as asking its parent through creel or leaving the change to the orch or the operator.
- **Evidence:** `internal/boardcli/intake.go:26-34`: the payloads cover only import and close.

**3. MEDIUM. A note whose author read keeps failing stays owed forever, with no signal.**
- **Changed text:** D13: "A per-issue author read that fails leaves the note owed: it is not mailed, stays out of the seen set and is read again on the next pass." Also the new D13 acceptance row "a note whose per-issue author read fails is not mailed and stays owed".
- **Problem:** A read that fails every time, such as for an issue that was deleted or transferred, retries on every pass. The note is never mailed, not even as left for the operator, and nothing tells the orch or the operator. The way forward never ends. Listing such a note as left for the operator would end it, as an unreadable author already marks an import in D15.
- **Evidence:** D15 itself treats "an author that does not read" as grounds to mark an entry. D13 chose retry-forever for the same condition.

**4. LOW. A provenance mark that "no verb clears" leaves no route back to triage.**
- **Changed text:** D15: "every write from the intake strand marks the entry it changes", together with "`outsider_text`, which no verb clears".
- **Problem:** When the agent's listing holds any outsider author, a labels-only addition to an existing note marks that note permanently. D14 then never promotes it. The operator can still promote it by hand, but neither they nor the orch can return it to autonomous triage once they have vetted it. The record names no way back and does not say there is none on purpose.
- **Evidence:** the D15 sentences quoted above; D14: "It promotes no note that carries D15's provenance mark".

Tool calls:
- grep of `internal/battencli` for `Use:` and of `internal/dobbyengine` for the failed and blocked states: my context lacked the batten verb set and how the dobby treats those states.
- `sed` of `internal/dobbyengine/pauselift.go:60-90` and grep of `internal/loomcli/resume*.go` for "batten": my context lacked whether `lym loom resume` reaches a batten-row halt.
