## Goal

```markdown
## Seen

The operator still finds runs that stand stalled with no one acting on them, at `beam.autonomy: full`.
The dobby's stall watch (`internal/dobbyengine/runstall.go`) should catch them:
an agent idle with no recorded wait, a gate hold or verify past its budget, or a row past its usual time.
A stall that stands goes to the dobby's nudge (`nudge.go`), then a chase, then a piecer at `full`, then a knock-off.

## Idea

Find the stalls the watch missed, and why.

- Read the hub's run records and hub events of the last 14 days, read-only: no run is started, resumed or changed.
- List each run that stood still past the watch's bound with no nudge, chase, piecer or knock-off recorded,
  and each stall whose chase or piecer ended with the run still standing.
- For each, read the code path that should have caught it and name the cause.
- The report, committed, holds one line per case, grouped by cause, with the run, the row, how long it stood and the cause.
- File one finding note per cause, not per case.
  A cause an open entry already covers, such as `step-loop-idle-stalled-unbounded`, goes in the report only, naming that entry.
- When the records hold no missed stall, the report says so, and no note is filed.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
