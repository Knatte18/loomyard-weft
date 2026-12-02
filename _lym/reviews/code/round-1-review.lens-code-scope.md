```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the board entry's Goal points and report anything unrequested or missing.

**Per decision.** The record has no `Added after Discussion` entries.
- **OD1** (lanes become a board feature): built by C1 and C2.
- **OD2** (never past `max_runs`, first free slot only): built by C5.
- **OD3** (a project whose released tasks all wait on other entries is dry, and the orch gets a notice): built by C6.
- **OD4** (several laneless-run fast-lane projects take slots in plain queue order): built by C5.
- **OD5** (heddle rule removed or rewritten when this lands): no change builds it. That is no finding: the entry schedules it for after landing, and the rule lives in the hub's records (`_bolt/HEDDLE.md:311`), outside this repository.
- **Design 1** (`lane` field set with a board write, `fast` the first lane): built by C1.
- **Design 2** (startable fast-lane task with no run going starts first, under `max_runs`): built by C4 and C5.
- **Design 3** (notice when no startable released task is left): built by C6, partly; see F1.
- **Design 4** (`board list --text` and README show the lane): built by C2 and C3.

**Per change.**
- **C1, lane field and its validation.** `task.go` (`Lane`, `LaneFast`, `normalizeTask`, `checkProjectFields`), `store.go` `UpsertPayloadKeys`, `replay.go` field row, `runlock.go` comment, `boardcli/cli.go` upsert help, `boardengine/doc.go` lane paragraph. Traces to Design 1 and OD1.
- **C2, listing lane column.** `store.go` `BriefTask.Lane` and `ListTasksBrief`, `boardcli/text.go` `laneText` and column, `boardcli/doc.go`. Traces to Design 4.
- **C3, README facts line.** `render.go` `laneLabel` and `projectFacts`, `boardengine/doc.go` render line. Traces to Design 4.
- **C4, `DobbyTasks` carries the lane.** `battencli/dobbyreads.go` `laneBeam` and `view.Lane`/`LaneBeam`. Forced by C5.
- **C5, fast-lane start order.** `starts.go` `TaskView.Lane`/`LaneBeam`, `fastLanes`, `fastLaneFirst`, `memberProjects`, `projectRunGoing`, and the prefix skip in `startReady`. Traces to Design 2, OD2 and OD4.
- **C6, dry notice.** `starts.go` `startableIn` and `noticeDryLanes`, `state.go` `DryLanes`, `loop.go` `lanePost`. Traces to Design 3 and OD3.
- **C7, docs.** `docs/overview.md` two lines, `dobbyengine/doc.go` bullets. Forced by C5 and C6.
- **C8, tests.** `project_test.go` rows and case, `TestStartReady_FastLane`, `TestStartReady_DryFastLane`. Forced by C1, C5 and C6.
- **C9, commit c1c317343.** Comment line-breaking fixes within the lines above. Forced by C1 to C7.

No change traces to nothing, and no commit carries a `Pattern-Departure:` trailer.

**F1**
- **Severity:** LOW
- **Class:** design
- **Location:** `internal/dobbyengine/starts.go:308-314` (`noticeDryLanes`) and `:297-301` (`startableIn`)
- **Summary:** The dry notice is narrower than Design 3 asks, in two ways.
  - Design 3 asks for a notice "when a fast-lane project has no startable released task left". The code also requires that no run of the project is going (`!d.projectRunGoing(...)`). So a project whose last startable task has started is noticed only after that run ends, which loses the lead time the entry's wording gives the orch.
  - `startableIn` treats a released task held by another machine's ownership, a start refusal, an adopt hold or a pause as startable. A project left with only such tasks never reads as dry, though none of its tasks can start.
- **Evidence:** The decision record `## Goal` Design 3 bullet (`_lym/discussion/decision-record.md:23-24`) and OD3 (line 8) say nothing about a run going. `starts.go:311` adds the run-going condition, and `starts.go:299` checks only `dependenciesHold`.
- **Defence:** `_lym/landing/summary.md:22` and `:39-40` state both narrowings as the writer's own design choices. The Seen paragraph ("each always have one run going or a task first in the queue") supports the first. Either way it is a reading of the entry that only the entry can settle, so it rates low.

No tool calls made. No throwaway repositories created.
