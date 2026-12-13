```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**What I ran:**
- `orchReleases`:
  - An empty `listed` returns false, so the line keeps the draft wording. Correct.
  - Every note at `full` with no overrides returns true. Correct.
  - One note whose cell override sets `release-draft` to operator returns false for the whole line. Correct, and it matches the summary's mixed-line decision.
  - A `ChainUnread` note reads `off`, which gives operator. It is never listed at `full`, so this is correct.
  - It differs from the offer when the made task leaves the note's project chain (bundled fixes). See F1.
- `releaseWaits`:
  - A note with no `ModuleWaits` and no older note sharing a label returns "". Correct.
  - Two notes that share `board`, the younger with one wait, give the younger "waits on `x`, the task made from `&lt;older&gt;`" and the older nothing. Correct.
  - Notes with equal `Created` values sort stably, so only the earlier one is "older" and no two notes wait on each other. Correct.
  - A wait that would close a cycle is not filtered out, unlike in `planOffers`. See F2.
- `triageItems` with `waits` false (the triage agent prompt and the proposal line) gives unchanged items. Correct.
- `triageLine`:
  - At `halts`, `darn-from-triage` is not `lym`, so the line asks for proposals and `releases` stays false. Correct.
  - At `full` it asks for drafts when `orchReleases` is false and for the release when it is true. Correct.
- `sweepLine`:
  - `releases` true and false both give the same structure as `triageLine`. Correct.
  - `sweepStep` builds the line only for the event record and the agent gets items with no waits. Correct.
- `triageHandOnLine`:
  - If every listed note became a task, `listed` is empty, `orchReleases` is false and the line keeps the draft wording. Correct.
  - Tasks the agent made are drafts, so they are absent from `ModuleWaits`. They are later offered with waits on the orch's released tasks, so ordering holds. Correct.
- `triageNotes`, the `ModuleWaits` loop:
  - A task with a run status counts, and so does one with a nil or empty status. A draft, done or abandoned task does not. Notes are skipped because of the kind check. This matches `isStartable` in `release.go`.
  - With a zero `Vocabulary`, every label, type labels included, counts as a module label. The hub wiring always loads the config, so this does not happen. Correct.
- `ModuleLabels` uses `DeleteFunc` on a clone with `IsType`. Nil labels give nil. Correct.
- `hubTriageDeps.Notes` when the config load fails: the call returns the error and `triageStep` fails the whole tick. See F3.
- `TestHubIntakeDeps_ReadsTheBoard`: `bug-task` carries `running · Darn-Write` and shares `dobby` with `idea-note`. The expected `ModuleWaits` is `["bug-task"]` and the other notes get none. Correct.

**Findings:**

F1 — MEDIUM, design, `internal/dobbyengine/triage.go:401` (`orchReleases`): the line reads the `release-draft` row from the note's own chain. A bundle goes to the project `board.bundled_fixes_project` names, and a task in that project reads its level and cell overrides through that project's chain.
- Evidence: `internal/hubgeom/tasksetting.go:58-77` walks from the entry up its project chain, picking up each entry's `run_settings`. `role-triage.md:52-53` puts bundled fixes in that project. `release.go:226-235`, the offer's `offered`, reads `m.deps.Level(slug)` of the made task.
- If that project sets `beam.autonomy` below `full`, or a cell override sends `release-draft` to the operator, the offer would leave the release to the operator, but the line asks the orch to release.

F2 — LOW, design, `internal/beamcli/dobbytriage.go:90-96`: `ModuleWaits` does not drop a task that already waits on the note, directly or through other entries.
- Evidence: `planOffers` in `internal/autonomyengine/release.go:131` skips such a task with `reaches(waitsOn, other.Slug, slug)`, since "the board refuses a cycle".
- A promoted note keeps its slug, so an open task whose `depends_on` names the note would close a cycle. The orch's `set-deps` with the named waits is then refused, and the line gives no way forward.

F3 — LOW, design, `internal/beamcli/dobbytriage.go:76-79`: a board config load failure now fails every triage tick, and the error is wrapped only as "read the board's notes".
- Evidence: `triage.go:287-290` wraps the error as "read the board's notes". `triageHandOnLine` (`triageagent.go:499-502`) fails the same way.
- The failure also stops lines at `off` and `halts`, where no waits are worded and the vocabulary is unused. The `LoadConfig` error gets no context saying it was the board config.

Tool calls:
1. Read `TaskSettingChainFromBoard` in `internal/hubgeom/tasksetting.go` and grepped the cycle walk in `internal/boardengine/dependency.go`, to see whether a note's chain runs through its project and whether the board refuses cycles. The reading manifest did not cover either.

No throwaway repositories created.
