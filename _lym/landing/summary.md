# Leave a beam's own new config keys out of the landing notice

The landing's config-change notice named every per-worktree key a beam's branch changed since its fork point, including keys the beam's own worktree set that neither the fork point nor the parent holds.
For a beam, `beam.pull_request` and `beam.window_placement` showed up as `base absent, tip …, parent absent`.
Those values are never meant for the parent, so the notice asked for no action and only cost the orchestrator a turn.

`configChangeNotice` in `internal/landingshed/finalize.go` now skips, on a beam's landing, every key whose base value and parent value are both absent.
The skip is keyed to the values, not to a list of key names, so it also covers per-worktree keys the beam adds later.
Every other key is named as before, with its base, tip and parent values.
A key that is absent on the base but that the parent holds, and a key whose tip differs from a base the parent also holds, still appear.

Closes #427

## Design decisions

- The new rule applies only when the landing is a beam's, the same condition that already leaves out `beam.account` and `beam.task_account`.
  A non-beam task's landing still names a key it adds that the parent lacks, since there the change may be meant for the parent.
- The rule is not limited to the `beam` module.
  On a beam's landing, a key absent on both sides is treated as the beam's own, in any module's file.
- The existing named-key exclusions (`beam.autonomy`, the triage, piecer and answerer keys, and so on) stay unchanged.
  Each is the worktree's own setting, so a child's value is never meant for its parent.
- The doc comment on `configChangeNotice` is shortened to carry the new rule.
  The `finalize.go` entry in the file-length ratchet in `cmd/lym/filelength_test.go` drops by one line to match.

## Tests

`TestFinalize_ConfigChangeNotice` gains a beam case.
`beam.yaml` adds `pull_request` and `window_placement`, and `shuttle.yaml` is a new file with `model`; none of the three is named.
`loom.yaml` changes `code_max_bounces` from a base and parent of 2 to a tip of 1, and it is still named as `loom.code_max_bounces: base 2, tip 1, parent 2`.
## Merge danger

**Door:** two-way
**Blast radius:** landingshed
