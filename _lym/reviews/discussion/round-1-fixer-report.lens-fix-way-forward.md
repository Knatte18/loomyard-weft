```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every way forward the fix introduced (refusals, next steps, rows, tests) can be reached and carried out from the state it names.

1. **MEDIUM. D2 day rule, the added sentence "An attempt whose by-SHA fetch failed after the listing ends the day like any listed one, its undated tags kept and counted."**
   This sentence overlaps the sentence just before it: "An attempt that could not list them, or stopped before its deletes, is failed and retried at most hourly that day."
   A fetch that fails on the first attempt of a machine lacking the old commits leaves every origin-only tag undated, so no delete runs.
   That attempt fits both "stopped before its deletes" (retry hourly) and the new "ends the day" rule, so the D2 job and its criterion row cannot tell which path to take.
   - Evidence: the two D2 bullets as changed.
   - Evidence: the D2 criterion now asks that the fetch-failed attempt end the day, while its retry row still keys on "a failed attempt".
   - A way to close it: define "stopped before its deletes" as a stop before the dating step, or say that undated-only attempts still end the day.

2. **LOW. D5's new clone paragraph** ("count as no work a local `archive/` tag … past the origin retention, that origin lacks and that no keep condition above keeps").
   It does not say what the work count does when the hub's config, and so the origin retention, cannot be read.
   That can happen in the stopped-clone hub this check exists for.
   Without that rule, the implementer has to pick between failing the existing-hub check (a new refusal with no way forward) and counting the tags as work (today's refusal).
   - Evidence: clone.go already loads config (`LoadConfig(ConfigDirs(l))` at `internal/fabricengine/clone.go:538`), so the read is reachable but can fail.
   - Evidence: D5 states the unread-origin rule but no unread-retention rule.
   - A way to close it: state that a retention that cannot be read counts as off, so the tags count as work as they do today.

No throwaway repositories created.

Tool calls:
- grep in `internal/fabricengine` for the callers of `countCommitsOriginLacks` and the config load in clone.go, to check that the clone rule can read the retention. My context did not have clone.go's call site or config access.
