```yaml
lens: fix-way-forward
outcome: reported
```

Task: check through the fix-way-forward lens that every refusal, next step, row and test the fix introduced can be reached and makes progress.

**Finding 1: LOW**
- **Changed text:** D4, "On Windows the runner holds a named kill-on-close job of its run through `proc.HoldNamedJob`, as `internal/shedverbs/loop.go` does", and D10, "On Windows it ends the runner's named job through `proc.TerminateNamedJob` instead".
- **Summary:** the stop verb has no stated result when the named job does not exist.
- **Evidence:**
  - The cited model logs a warning and goes on when `HoldNamedJob` fails (`internal/shedverbs/loop.go:296-299`).
  - `TerminateNamedJob` then returns `false, nil` (`internal/proc/namedjob_windows.go`, the `ERROR_FILE_NOT_FOUND` branch).
  - By the new D5 row, a stop mark with a live runner settles "nothing yet". The mark is only read right before step 7 and before an outcome is written.
  - A stop during the script therefore ends nothing until the script exits or `timeout_min` passes, and the caller is not told.
- **What would close it:** either the runner ends as failed when it cannot hold the job, or the verb reports that it found no job and that the mark takes effect when the script ends.

**Checked and sound**
- **Beam member refusal (D3):** the outermost open beam is an entry `depends_on` can name, and `metBelow` meets it once the beam is done.
- **Front task cycle:** `front` is set only by the filing write (`internal/fronttask/doc.go`, `internal/boardengine/front.go`), so the refusal at the `depends_on` or `holds` write covers every route.
- **"Not started" from step 5:** it returns the action to released. D3's start conditions then hold it until the front task or the adopt hold is gone, so it does not loop.
- **Script gone from the config:** the action ends as failed, and a new release retries it once the operator restores the script.
- **Stamp that names another script:** the action goes back to draft, and D8's line on a forgotten draft reports it.
- **Stop on another machine:** the refusal names the machine on the entry. If the prime has moved, D5 settles the run as unknown.
- **30-minute limit:** the action settles, and the report names the restart.
- **Prune by the `Land` row while the action runs:** this is reachable, because the row can hold the land lock while the runner still waits in step 2.
- **Editor path row (D2):** `dispatch` takes `terminal` as a parameter, so a test can reach the path.

**Tool calls**
- Grep for how `front` is set and changed in `internal/boardengine`, `internal/boardcli` and `internal/fronttask`: my context did not show whether an existing task can become a front task.
- Grep for beam rules on `depends_on` in `internal/boardengine`: my context did not show whether a beam is refused as a dependency. The grep showed no such refusal.

No throwaway repository was created.
