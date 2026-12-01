# Let a parent decision clear a failed Webster batch; accept agent reports

A batch failed with `create-not-done` on a Create target its plan card spelled `plan:NORCE.Models.Tests#...`.
The parent then recorded `--drops-create` without the `plan:` prefix, and the drop matched nothing.
`recover-batch` spawned a counted recovery, which failed on the same finding and used up the batch's last recovery.
Once the drop was recorded correctly, nothing re-ran the done-check on the committed head.
The only way forward left was `reset --to batch-start`, which threw away eight commits, all six cards built and the batch gate passed.
This change closes each step of that path.
It also fixes three report problems the same run hit.

## A drop that matches no card is refused, and named where the batch fails

- `lym loom decision add --drops-create <target>` refuses a target that is not a Create target as a card of the run's plan spells it.
  The refusal names the closest spelling a card uses and the card that uses it, measured by edit distance.
  A run with no plan, or a plan naming no Create target, refuses the flag outright.
- When a done-check fails, the post-batch checks list each recorded drop that no card spells, with the closest spelling.
  A parent who mistyped a drop sees why it skipped nothing in the batch failure itself.
- The shared matching lives in `runplan`: `CreateTargets`, `ClosestCreateTarget` and `UnmatchedDropReasons`.

## recover-batch re-checks a done-check failure before it spends a recovery

- A batch that failed on done-check findings alone records the report the failure archived, in the new `BatchState.DoneCheckReport` field.
  `failBatch` clears the field for any other failure, and a fresh attempt starts without it.
- `recover-batch` first calls `websterengine.RecheckFailedBatch`.
  It applies only when the archived report is OK and HEAD is still the head the batch failed at.
  The batch must also hold no suspect path, no uncheckable finding and no amendment left to render.
  It re-runs the post-batch checks from that report at HEAD, so it reads the decision record as it stands now.
  When they pass, the batch is recorded done with no strand and no counted recovery, even after its recoveries are used up.
  The envelope carries `"rechecked": true`.
  When they fail again, the batch is re-failed on the new findings, and the call goes on to the recovery spawn as before.
- The create-not-done way forward of an exhausted batch now offers the dropping decision beside the reset steps.
  Every way forward that offers the drop asks for the target spelled as the card spells it, and says that `recover-batch` re-runs the done-check without spending a recovery.
- The run-entry dead-end refusal names this route for a batch it applies to.
  The `recovery_exhausted` refusal names the reasons the batch last failed on.

## Report and record-batch take what an agent writes

- `ParseReport` decodes a report that fails strict YAML a second time.
  On that pass, every plain `need`, `journal`, `reason` or `holds` value that holds `: ` is double-quoted, and the result is taken when it decodes.
  A NEEDS_PARENT question written as prose with a colon is no longer refused, so it no longer costs a recovery to re-file.
  A report broken in any other way is still refused with the first error.
  The implementer stencils ask for those fields double-quoted.
- The report gains `signature_changes`.
  Each entry names a target built with other parameters or return types than its card declared: the declared signature, the built one and the reason.
  The digest carries the list.
  Master's progress lines and the next batch's digest line render it, and Master's summary names each entry.
  Later batches and the review then stop trusting the card's declaration for those targets.
  Master's digest field list and both implementers' report blocks name the field.
- The warning that several fork transcripts count toward a batch now lists those transcripts and says it leaves the verdict unchanged.

## Implementer baseline captures

The Webster and Weaver implementer stencils now cover a card that asks for expected values captured from a run of the old code.
The implementer runs that capture before its first edit of the code that produces the values.
It never takes the values from the new code, and never reads the old code in place of the run.
When the capture can no longer run, it reports `NEEDS_PARENT` naming the capture and the commit it needs.

## Design decisions

- The re-check sits inside `recover-batch` rather than in a separate verb.
  The way forward a create-not-done failure already gave ("record the drop, then `recover-batch`") becomes true as written, and Master's failure ladder needs no new rung.
- A drop is refused rather than normalised.
  Stripping a `plan:` prefix or a parameter list could match a different member, and a dropped Create skips that member's done-check silently.
  The refusal names the exact spelling to pass instead.
- The re-check applies only when HEAD has not moved since the failure.
  Work committed since then belongs to a recovery to account for, so that case goes on to the spawn as before.
- `signature_changes` is informational, like `renames`, and changes no verdict.
  A recovery's digest lists the signature changes its own report gives; earlier attempts' entries are not merged in as renames are.

## Merge danger

**Door:** two-way
**Blast radius:** webster
