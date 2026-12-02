```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for the callers, docs and rules that describe or read it, and checked whether the diff updates them.

**Per change, the set found and whether it is covered**

- **`lane` upsert key** (`boardengine.UpsertPayloadKeys`, `store.go:633`): readers are `upsertAllowedKeys` (`store.go:637`) and the boardcli upsert help (`cli.go:700`, the Use line and the Long text). All are covered.
  - The board skill `plugins/ly/skills/board/SKILL.md:22-30` says which fields a project carries (`order`, `beam`) but not `lane`. **Not covered** (finding 2).
- **`Task.Lane` field and its validation** (`task.go`): the replay field table (`replay.go:214`), the run-lock scope comment (`runlock.go`), `BriefTask.Lane` and `ListTasksBrief`, and the boardengine doc. All covered.
- **`BriefTask.Lane` JSON and the `list --text` lane column**: `RenderCompact`, its doc comment and `boardcli/doc.go`. Covered. The JSON key is additive and omitempty, so existing readers are unaffected.
- **README facts line** (`projectFacts`): its doc comment and `boardengine/doc.go:171-174`. Covered.
- **Dobby start order** (fast-lane tasks go ahead of the release queue):
  - `dobbyengine/doc.go`, the `startReady` doc comment and `docs/overview.md:903`: covered.
  - `plugins/ly/skills/board/SKILL.md:198` still reads "A parent's dobby starts its released tasks in queue order: its front task first, then the oldest release first." **Not covered** (finding 2).
  - `internal/boardengine/doc.go:278` ("its dobby starts them in that order") is left the same, and is now incomplete. **Not covered**, folded into finding 1.
- **`State.DryLanes` state key**: its only writer is `noticeDryLanes`, through `UpdateState`. It is additive and omitempty, so `PATTERN-tolerant-records` holds. Covered.
- **`TaskView.Lane` and `LaneBeam`**: the only producer is `battencli.DobbyTasks`, and the only consumer is `dobbyengine`. Covered.
- **Heddle fast-lane rule** (`_bolt/HEDDLE.md:311`): it lives in the hub's records, outside this repository, and the record asks for its rewrite only after this lands. Nothing in the diff's reach.
- **Repository rules**:
  - `PATTERN-code-conventions` (a `doc.go` documents only its own package) is broken by the new `boardengine/doc.go` paragraph (finding 1).
  - `PATTERN-config-key-names`: `beam.max_runs` and `beam.hub_max_runs` appear in full. Holds.
- **Declared PATTERN changes**: the directive declares none, so nothing is checked.
- **Commit messages and departures**: none of the three commits in the range carries a `Pattern-Departure:` trailer, and none claims to agree with a reference or to improve something. Nothing to judge.

**Findings**

1. **BLOCKING · consistency · `internal/boardengine/doc.go:57`.** The new paragraph says "The dobby of the worktree that starts a fast-lane project's tasks keeps one run of the project going." That documents what dobbyengine does, not what boardengine does, which breaks `PATTERN-code-conventions` ("a package's `doc.go` documents only that package"; evidence: `pattern/PATTERN-code-conventions.md`, Go documentation rule).
   - The same paragraph leaves the boardengine Release queue section (`doc.go:278`, "its dobby starts them in that order") unchanged and now incomplete.
   - Fix: drop the dobby sentence. boardengine's doc should state only the field's board meaning: a project carries the lane, and `fast` is the one lane.
2. **MEDIUM · consistency · `plugins/ly/skills/board/SKILL.md:198` and `:22-30`.** The board skill is what an orch or agent reads to learn board writes and queue order, and the diff leaves it stale.
   - Line 198 still says the dobby starts released tasks with "its front task first, then the oldest release first", with no fast-lane exception.
   - The project-kind paragraph (lines 22-30) lists `order` and `beam` but not `lane`.
   - The entry's operator decision is that the fast lane "is no longer a rule the orch must remember", and the field is "set with a board write". The skill is the doc that would teach that write.
   - Fix: add `lane` to the project paragraph (`"fast"` puts the project's tasks first; `""` clears it). Add the fast-lane exception to the queue-order sentence on line 198.

**Tool calls**

1. Grepped for other lists of the upsert keys, because the manifest had no search for readers of `UpsertPayloadKeys`.
2. Grepped for `UpsertPayloadKeys` and `upsertAllowedKeys` callers and for docs that mention `board upsert`, to find the docs and stencils that describe board fields.
3. Grepped boardengine's per-field `order` handling, plus `SKILL.md` and `contracts/orchrole`, to see where project fields and queue order are described.
4. Read `SKILL.md` lines 15-35 and 190-205, `boardengine/doc.go` lines 272-284, and the overview's queue lines, to confirm the stale statements.

I created no throwaway repositories.
