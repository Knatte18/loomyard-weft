# Leave a beam's own new config keys out of the landing notice

When a task branch changes its per-worktree config files, Finalize sends the orchestrator a one-line notice.
The notice names each changed key and asks for every change meant for the parent to be re-applied on the parent's copy of the file.
A beam's own branch triggered it for keys such as `beam.pull_request` and `beam.window_placement`.
Those keys are absent at the fork point and on the parent, and are set only in the beam's worktree.
They are never meant for the parent, so the notice asked for no action and only cost the orchestrator a turn.

A beam's landing now leaves out every key that neither the fork point nor the parent holds, in any module's file.
The existing exclusions stay: the beam's own scheduling and triage keys on every landing, and `beam.account` and `beam.task_account` on a beam's landing.
A task's landing is unchanged: a key it adds that the fork point and the parent both lack is still named,
since such a key on a task branch may be meant for the parent.

## Design decisions

- The rule is general rather than a list of `beam.pull_request` and `beam.window_placement`:
  any key absent at both the fork point and the parent was set by the beam's own worktree,
  so a later beam-only setting needs no new entry.
- The rule applies only to a beam's landing.
  A task branch has no pair-level settings of its own, so a new key on it is more likely a change meant for the parent.
- `internal/landingshed/finalize.go` is on the file-length ratchet.
  Its doc comment on `configChangeNotice` is tightened so the file shrinks, and its ratchet entry is lowered to match.

## Tests

`TestFinalize_ConfigChangeNotice` gains a row for a beam's landing whose `beam.yaml` adds `pull_request` and `window_placement` and whose `shuttle.yaml` adds `model`, all three absent at the fork point and on the parent, beside a `loom.yaml` key changed away from both.
The notice names only the `loom.yaml` key.
The existing row for a task's landing still names `shuttle.model: base absent, tip x, parent absent`.

## Merge danger

**Door:** two-way
**Blast radius:** landingshed
