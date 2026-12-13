```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its siblings, docs and sets.

Findings whose set I left unchecked: none.

1. **MEDIUM** — `internal/dobbyengine/reinterpret.go`, `FlagTriageBatchCap`: F1's fix named the Bolt file, worktree files and board `run_settings`, and `run_settings` is left out.
   - `beam.triage_batch_min` is settable in a task's `run_settings` (`set-triage-keys` row, `docs/overview.md`), so a board entry holding 15 gets the new cap with no flag.
   - The function reads only `existing` and the worktree files, and its doc comment does not say board entries are skipped.
   - The report must at least record this as `fixed-differently`, with that gap named.

2. **LOW** — F3, the sweep skip: the sweep's own skip lists were not updated.
   - `internal/dobbyengine/doc.go:954-957` ("A sweep line skips …") and `docs/overview.md:2437` ("A sweep line skips a Sketch, …") omit a note that waits for its run.
   - `docs/overview.md:2379` and the `triage_wait_h` comment in `internal/dobbyengine/template.yaml:29` still say a sweep line takes a covered note past that age.
   - Only the triage bullet at `doc.go:894` mentions it.

3. **LOW** — F4: the `filed_by` comment in `internal/boardengine/store.go:434` was left as it was.
   - It still says "the write that adds a note from a run agent's session stamps it".
   - A run of another hub now stamps nothing. `task.go` and `boardengine/doc.go` were updated to say so.

Outside my lens: the way forward `--set triage_batch_min=240`, offered "to let them wait longer", would lower a hub value already above 240.

Tool calls:
1. `git grep` for stale waiting wording: failed on a pathspec; my context lacked a repo-wide search for these phrases.
2. `git grep` for `StrandName`/`HubShortname` wiring and reinterpretation lists: my context's earlier search did not cover every board session constructor after the change.
3. `git grep` for stale wording, rerun: repo-wide hits were not in my context.
4. `git grep` for where `NameShortname` is set: needed to check that the stamp compares the same shortname a session name carries.
5. `grep` of the sweep and run-status docs and `hubgeom`'s shortname read: those doc passages were not in my context.
