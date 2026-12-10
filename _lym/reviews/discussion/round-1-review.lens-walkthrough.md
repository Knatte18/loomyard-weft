```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each Decision's mechanism step by step on a concrete case and checked its end state against the Decision's purpose. Four findings, two MEDIUM, one MEDIUM-to-LOW and one LOW.

**Decisions walked:**
- **D1** — a board task with recipe `raddle` under batten: the loader admits it, since `recordOnly` finds no build or Finalize row (`internal/shedbuild/loomcontract.go:52`). Purpose met.
- **D2** — the operator runs `lym board promote S --recipe raddle` on a Sketch note: the task guard is skipped because the operator's session has no run-agent strand (`taskguard.go:13`). The entry becomes a task, `IsSketch` reads it false (`sketch.go:35`), and D2 states that it is released. Purpose met.
- **D3** — a darn part filed as discussed: Record-Write copies the stored record, which needs a record on the board when the run starts. Met only if D9 delivers that record; see finding 1.
- **D4** — the agent spawns with the `raddle` key and its stencil. Purpose met.
- **D5 / D6** — a `tasks` proposal with two parts: a part record carries its criteria whole, so every decision id it builds appears in a criterion. Purpose met.
- **D7, key off** — first pass of `raddle-propose`, then `raddle-approve`, then the session ends on the approval record. Purpose met on the first session. Broken on a D8 return; see findings 2 and 3.
- **D7, key on** — the session ends on the proposal file and the gate passes. Purpose met on the first session. Broken on a D8 return; see finding 2.
- **D8** — a weighed entry's `revised` stamp changes before filing, Raddle-File's re-check fails and the run returns to Raddle-Write in a new session. The purpose (a revised proposal, filed) is not met; see findings 2 and 3.
- **D9, done-marking** — the Sketch entry is marked done in the same write:
  - The run lock admits it: `scopeChanged` ignores Status (`runlock.go:185`).
  - Later status writes skip a done entry: `SetRunStatus` (`board.go:203`) and `MakeSketch` (`sketch.go:77`).
  - Teardown keeps a done entry: `settleClaim` returns `claimKeep` for a status that is not a run status (`pairteardown/claim.go:39`).
  - Held.
- **D9, step 2 before step 3** — the part records against the board's record store: broken; see finding 1.
- **D10** — Land prunes the done Sketch, and `lym board raddle` reads the store. Purpose met.
- **D11** — BeamUp on a project that a proposal filed mails the hand-off once. Purpose met.
- **D12 → D13** — a darn run writes `_lym/usage/*.json` into its task worktree, the run lands and its pair is torn down, then `lym report cost` runs. Broken; see finding 4.
- **D14** — reads the raddle store and D13's actual costs. It inherits finding 4.
- **D15** — the glossary row. Purpose met.

**Findings:**

1. **MEDIUM, design, D9 steps 2–3** (`decision-record.md`, D9). Step 2 makes each part's `decision-<slug>.md` before step 3 creates the entries.
   - The board's one record writer, `StoreDecisionRecord`, refuses an absent entry (`internal/boardengine/decision.go:42`).
   - That record file lives beside `board.json` (`decision.go:3`), and only that writer sets the `discussed` flag (`decision.go:59`).
   - The record names no path that files an entry as discussed together with its stored record in one board write.
   - Step 3 releases the parts. If the run crashes, or the records are stored after that write, dobby can start a released part that has no stored record. Record-Write then renders the record from the entry's body, which defeats D3.
   - Fix: D9 states how step 3 writes each entry, its `discussed` flag and its record file in one `boardengine` write. Step 2 becomes preparing the record content, not storing it.

2. **MEDIUM, design, D8's return path with D7** (`decision-record.md`, D8). Raddle-File's Stuck return starts a new Raddle-Write session, but the previous session's output file is still on disk: the proposal file (key on) or the approval record (key off).
   - Shuttle refuses a spec whose output file already exists: "a pre-existing file would satisfy the file contract immediately" (`internal/shuttleengine/spec.go:201`).
   - Done is decided by the output file existing (`wait.go:1341`).
   - The record says nothing on archiving or removing that output before the new session. So the return either fails at spawn or, if a guard is bypassed, ends at once with the unrevised proposal or the stale approval.
   - The key-on agent must revise the existing proposal, so deleting it is not a fix by itself.
   - Fix: D8 names what the return does with the proposal and approval files before the new session, for example archiving the approval and moving the proposal to an input path. It also states which file the new session ends on.

3. **MEDIUM-to-LOW, design, D7 notice after a D8 return** (`decision-record.md`, D7; acceptance criterion "D7: … posts the waiting notice on its first pass only"). After an interactive-mode return, the revised proposal needs a new approval (D8). But `raddle-propose` posts the waiting notice only on its first passing call per run, so the parent orch and the operator get no notice that a proposal waits again.
   - Fix: post the notice on the first passing `raddle-propose` of each Raddle-Write session, while the cold proposal is still stored once per run.

4. **MEDIUM, design, D12 → D13** (`decision-record.md`, D12 and D13). D12 writes the usage files under each run's tracked `_lym/usage/`, in the task worktree. D13 reads "the usage records of landed runs in its window" but never says where it finds them once the pair is torn down and its weft branch is archived and deleted.
   - That teardown behaviour is the PATTERN-push-both-sides text in the overview.
   - `reportengine/archivedrecords.go:1` only decodes records that "archived runs hold", and nothing in the record says D13 reads that archive.
   - Record-only runs (motif, raddle) have no Finalize row, so they never write a diff size and never count as landed. Their cost never reaches D13's cells.
   - Fix: D13 names the source it reads, such as the archived weft refs or a copy taken at Land. It also states how a run that has no Finalize row is counted.

Tool calls:
1. `grep` on `boardengine/decision.go`, `darn-recipe.yaml`, `allOutputFilesExist`, `reportengine/archivedrecords.go` — the record store, darn's rows, how shuttle decides done and where reports read archived runs were not in the manifest.
2. `grep` for code that removes stale output files in shuttle and loomshed — needed to see what happens to an existing output file at re-spawn; the manifest lacked it.
3. `grep` on `pairteardown/claim.go` claim functions — the manifest held only `writeBoardClaim`, not when teardown calls it.
4. Read `pairteardown/claim.go:20-149` — `settleClaim`'s handling of a done entry, to check D9's done-marking survives teardown.

I created no throwaway repositories.
