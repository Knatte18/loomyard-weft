```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and the result**

- `startReady` lane prefix, normal case. A fast-lane task `l1` is ready, the project has no run, and `max_runs` is 1. `l1` is at index 0, below `laneFirst`, so it starts. Its own place further on is skipped through `d.flights`. Correct.
- `startReady` lane prefix, when `SpawnPass` fails. `startFirstPass` → `refusedStart` writes the backoff to disk and adds no flight. At the task's own place further on, `d.flights` misses the slug. `attempt := current.Starts[task.Slug]` reads the snapshot taken before the loop, so `NextTry` is zero and the spawn runs a second time in the same tick. Wrong: see finding F1.
- `startReady` lane prefix, project with a run going. Run `busy` is halted and listed, so `projectRunGoing` is true and `l1` is skipped in the prefix. It is weighed again at its queue place. Correct.
- `startReady` lane prefix, two tasks of one project (`l1`, `l1b`). `l1` starts and enters `d.flights`, so `projectRunGoing` is true for `l1b`, which is skipped. Correct.
- `startReady` lane prefix, first task held by backoff or pause. The second task of the same project starts, still one per project. Correct.
- `startReady` with an open front task. `laneFirst` is 0 and the prefix is never built. Correct.
- Caps, prefix at the cap. `running >= MaxRuns` breaks before the prefix task. The hub cap, task limit and hub read failure all break the one loop. Correct.
- `fastLanes`, prime dobby (`geom.Slug` empty). A plain project under the prime has `LaneBeam` empty, so it matches. A beam's project has `LaneBeam` set to that beam, so it does not match at the prime. A done project is excluded. Correct.
- `fastLaneFirst` with no lanes. Returns `tasks, 0`. Correct.
- `fastLaneFirst` with a lane but no ready member. `first` is nil, so it returns `append(nil, tasks...)` and 0. Correct.
- `memberProjects` on an empty task list. Returns an empty map, and lookups give "". Correct.
- `projectRunGoing`: a done run that is still in flight is caught by the `d.flights` loop. A run whose entry ended is excluded. Correct.
- `startableIn`: a project with only drafts returns false (dry). A released task with dependencies pending and `PlanAhead` set returns true (not dry). Correct.
- `noticeDryLanes`, first dry tick. `noticed` is nil, `dry` is `[p1]`, the notice posts, `kept` becomes `[p1]` and the state is written. Correct.
- `noticeDryLanes` on a later tick. `kept` equals `noticed`, so nothing is posted or written. Correct.
- `noticeDryLanes` when the post fails. The failure is logged once per episode and `kept` is unchanged, so the post is retried next tick. Correct.
- `noticeDryLanes` when the project is no longer dry or its lane is cleared. It drops out of `kept`, the state is written, and the notice re-arms. Correct.
- `noticeDryLanes` when `UpdateState` fails. A warning is logged and the next tick posts the notice again. The log line names this, and it is accepted. Correct.
- `noticeDryLanes` with nil `noticed`. `DeleteFunc(Clone(nil))` is nil, `slices.Equal(nil, nil)` is true, and nothing is written. Correct.
- `noticeDryLanes` after an early return (catch-up owed, `MaxRuns` 0, ready beam, error). The notice is skipped that tick and nothing is left inconsistent. Correct.
- `laneBeam` / `DobbyTasks`. An open beam project resolves to its own slug. A plain project under beam B resolves to B. A done beam resolves to `ParentBeam`, which skips done beams. A non-project entry, or a project with no lane, leaves `Lane` and `LaneBeam` empty. Correct.
- `normalizeTask` with a lane on a task or note. Refused with a way forward. Correct.
- `checkProjectFields` with `"slow"`. Refused. Lane `""` passes. Correct.
- `scopeChanged`: `Lane` is not compared (`runlock.go:229-251`), so a run-held project takes the change. Correct.
- Replay table: the `lane` row is present, and an old record without the field gives the zero value. Correct.
- `UpsertPayloadKeys` lists `lane`. Correct.
- `laneText` / `RenderCompact`. With no lanes, the width is 0 and the column is omitted. With a lane, it renders as `lane fast`. Correct.
- `projectFacts` with `Lane` empty. No part is added. Correct.

**Findings**

- **F1. MEDIUM, design.** Location: `internal/dobbyengine/starts.go:172-230` (`startReady` with the `fastLaneFirst` prefix).
  - A fast-lane task whose first-pass spawn fails is spawned again in the same tick.
    - It appears twice in `candidates`: in the prefix and at its queue place.
    - `startFirstPass` records the refusal only on disk through `refusedStart` and adds no flight.
    - At the second occurrence, the in-flight check misses and the backoff check reads the stale `current.Starts` snapshot taken at `starts.go:157`.
  - So a second `SpawnPass` runs in that tick. `running` is incremented twice, so one failed task takes two slots that tick. The second `refusedStart` doubles the backoff interval through `nextStartTry` right away.
  - Before the diff, each task appeared once, so this could not happen.
  - Evidence:
    - `starts.go:198` (`attempt := current.Starts[task.Slug]`)
    - `starts.go:225-229` (`running++` comes before `startFirstPass`)
    - `starts.go:559-563` (a failed spawn sets no flight)
    - `starts.go:676-683` (the backoff doubles when `Interval > 0`)
    - `starts.go:265` (a prefix task keeps its later place)
  - Fix: skip a slug at its later place once the prefix weighed it this tick, for example with a set of slugs already weighed. Or remove the prefix tasks from the rest of the list instead of repeating them.

**Tool calls**

1. `sed`/`grep` of `internal/boardengine/runlock.go:225-260` and the upsert key lines in `store.go`. My context had the comment for `scopeChanged` but not its body, so I needed it to confirm `Lane` is not compared and that the upsert keys include `lane`.

I created no throwaway repositories.
