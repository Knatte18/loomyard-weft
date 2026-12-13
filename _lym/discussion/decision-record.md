## Goal

```markdown
## Why

From 2026-12-11 21:33 to 2026-12-13 the hub's gate config held the farm at one slot and `-p=2` for tier1 and tier2 on `septim`
(`farm.slots` and `farm.tier_parallel.septim`), to keep a game on Septim smooth.
A whole-tree tier2 call on the farm rose from about 75 s of wall to about 200 s.
The operator then removed both keys and raised Septim's WSL to 16 processors (`.wslconfig`).
This bench measures tier2 on the farm as it stands now.

## Method

- The darn writer runs, from its own pane in its own worktree at its base commit with no local change,
  `lym gate test --tier 2 --host farm ./...` three times, one call at a time, with no other call of its own in between.
- A call counts only when its run record under `_bolt/.lym/gate/runs` names `host: septim`
  and its log's first line shows the `-p` the farm built with.
- From each record and log: wall, slot wait, the farm's queue at placement, the `-p` value, and the five slowest packages.
- As the before figures, the writer reads the existing whole-tree tier2 farm records of 2026-12-11 (`-p=16`)
  and 2026-12-13 (`-p=2`) from the same directory, without running them again.

## Caps

- Three gate calls, tier2 alone, on the farm alone; no other tier, no local run, no repeat beyond three.
- The writer changes no production code and no config; it writes the report alone.
- When a call fails or lands off the farm, the writer records that call as it was and makes no fourth one.

## Report

`docs/research/farm-tier2-after-throttle.md`, with the research index's yaml header:
a table of the three calls beside the medians of the two before sets,
and a short reading of what share of the change `-p` explains, set against load from other calls named in the queue at placement.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-13): The after figures come from other runs' whole-tree tier2 farm records

Decision: The writer runs no gate call. As the after set it reads the first three whole-tree tier2 run records under _bolt/.lym/gate/runs whose host is septim, made after the throttle came off at 2026-12-13T19:50:02Z (bolt commit eaeefb94ae), by other runs' gates such as Finalize; their logs' first line must show -p above 2. It waits for them with lym's own wait verbs or by checking the directory at most every 10 minutes, and when fewer than three exist 6 hours after its start, it reports with those it has. The refused call counts as no call.

Rationale: lym refuses a run agent's whole-tree tier2 call and the orch runs no test itself; whole-tree tier2 farm calls come from every Finalize, so the same measurement needs no new call.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
