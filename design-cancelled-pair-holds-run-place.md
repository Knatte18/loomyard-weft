# A cancelled run with a kept pair still holds a beam.max_runs place

`cancelled-pair-holds-run-place` · Task · bug, dobby, batten · running · Code-Burler-Review

Imported from [issue #402](https://github.com/Knatte18/loomyard/issues/402).

## Seen

A run cancelled with `lym batten cancel <slug>` without `--remove` keeps its pair, as intended.
Fourteen hours later, `lym beam status` still lists it among the dobby's runs as `running  6.11 PR-Review ... full pass owed`,
beside the line `kept pair, cancelled ...; way forward: lym fabric remove <slug>`.
The run counts toward `beam.max_runs`: with two live runs and the cancelled one, a third released task shows `waits on beam.max_runs 3` and does not start.

## Expected

A cancelled run holds no run place and is not listed as running, whether or not its pair is kept.
The dobby owes it no pass.

## Workaround

Remove the kept pair with `lym fabric remove <slug>`, which frees the place.