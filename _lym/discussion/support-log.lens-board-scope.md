```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record against the board entry, the board, `lym loom peers` and the board notes. I found no decision note for this task and no landed parent commit.

**Findings**

1. **MEDIUM, `decision`, D3 and D1 (the `halts` row cells).** The entry's own idea and the record disagree on design calls at `halts`.
   - The entry defines `halts` as "the orch settles halts and run-level calls, the operator still decides releases and design".
   - D3 gives the orch `record a design choice with lym loom decision add` and `answer an agent's design question` at `halts`. That is today's `true` behaviour, carried over unchanged.
   - Question for the parent: does "design" in the entry mean Discussions and motif work, which stay the operator's in D3, or the run-level design calls (`decision add`, agents' design questions), which D3 gives the orch at `halts`?

2. **MEDIUM, `decision`, Goal point 2 and D3 (the `full` column).** The entry asks that under `full` the orch "builds every buildable note itself, never stopping to ask". The record keeps every `full` verdict as it is today.
   - D3 states that no verdict changes, so a note that needs design still waits at `full` for the operator's motif call. A motif run's Discussion already runs autonomously under autonomy, because `ApplyAutonomy` forces interactive off.
   - So the record meets point 2 only through the triage wake-ups of D6 to D9. Making a motif task, a project and setting profile `wide` stay `operator` at `full`.
   - The support log rejects widening `full` as "a choice the entry does not make". The entry's "full must be full" plausibly is that choice.
   - Question for the parent: under `full`, may the orch make a motif task from a note that needs design, or does such a note keep waiting for the operator?

3. **LOW, `scope`, Goal point 3 and D6 (defaults).** The entry singles out loomyard as having "many bug and enhancement notes" to triage in clusters.
   - The template keeps beam.triage_types at `[bug]`, so loomyard's enhancement notes still wake no one until someone sets the key.
   - No decision says who sets loomyard's value. Per Step 3 it is the hub orch or the operator, not the run.
   - Fix: name in D6 or Open risks that the operator or the hub orch sets beam.triage_types for the hub, never the run.

**Goal points**

- **Point 1, rename `on`:** met by D1 and D2.
- **Point 2, `full` is full:** partly met. The triage wake-ups are met; see finding 2.
- **Point 3, cadence per hub and beam:** met by D6 to D9. The covered note types are part of the setting (D6), immediate and batch semantics are D8, and the cadence is independent of the level per D9. See finding 3 on loomyard's default.
- **Point 4, rules at lym level:** met by D3 to D5. The table covers every action the entry lists: promoting and releasing notes, motif tasks, projects, raddle splits, the queue, config and review rounds. Role text, docs and refusals are rendered from or checked against it.
- **Idea, migrate `true` and the old names:** met by D2.

**Entries, peers and parent commits checked**

- **This task's entry (from context):** goal points as above.
- **fix-wave (P5), the bundled-fixes project:** no conflict. D3 and D9 keep the role's "project the hub's board rules name for bundled fixes".
- **no-record-later-notes:** no conflict. It touches `internal/dobbyengine/tidy.go` and board-policy, which is only a text overlap with the dobbyengine package.
- **clone-tests-shared-hub:** no conflict. It touches only hubreconcile tests.
- **area-seccomp-core:** no conflict. Its edit to `pattern/PATTERN-config-layers.md` is a shared bookkeeping file.
- **landing-lock-rerun-waste:** no conflict. Its edit to PATTERN-landing does not touch the review-ends-on-operator rule D3 relies on.
- **farm-rootmode-userns-test, farm-dotnet-system-libs, finalize-tiers-off-farm:** no conflict.
- **Parent commits:** `lym loom peers` lists none.
- **Decision notes:** none titled `Decision for autonomy-levels-rules:` on the board. The record has no `Added after Discussion` entries.

**Tool calls**

- `lym loom peers`: my context held the board list and entry but not the peers' changed paths or the parent commits.
