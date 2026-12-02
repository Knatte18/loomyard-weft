---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

## Changes

- F1, F2, F3 and F4 share files, so they are one commit (`b29d1cfed`).
  - F1: `narrowedSteps` in `internal/gatecli/tierrun.go` now returns one unsplit step under the tier's own command when `rest` is empty and `shares` is not, with an empty line.
    The docs of `narrowedSteps` and `runInvocations`, `internal/gatecli/doc.go` and `_lym/landing/summary.md` state this.
    The last row of `TestRunInvocationsCoveredTierShares` now expects `narrowed ./b -count=1\nwhole ./b\n` and no stderr.
  - F2: `TestRunInvocationsCoveredTierShares` calls `tiergate.Require(t, 1)`.
  - F3: `cachedCoveredTiers` also requires `{args}` in the covered command, with its doc, `doc.go` and `summary.md` updated.
    The fixture's covered command gained `{args}`, and a new row covers a covered tier whose command lacks it.
  - F4: the docs of `runTierCommands` and `tierCommandEnv` name the tier's own command and the covered share's env apart.
- F5 is its own commit (`b48f11661`): `Covers` in `internal/gateslot/tiers.go` and the `covers` text in `internal/gateslot/template.yaml`.
- The self-check's three LOW findings are in `61ee45a87` and the summary edit (see Self-check).
- A gate finding then flagged two wrapped comment lines in `internal/gatecli/doc.go`, added by the self-check fix.
  Each now breaks at a sentence boundary, one sentence per line, in a further commit.
- `lym loom validate-description` passes after the last edit of `_lym/landing/summary.md`.

Red-checks, each run through `lym gate test --tier 1 ./internal/gatecli -- -run TestRunInvocationsCoveredTierShares`:
- With the `default:` case of `narrowedSteps` broken back to returning the covered steps and a line, the row "an invocation whose packages would all go to a covered tier runs unsplit under the tier's own command" failed.
- With the `{args}` condition removed from `cachedCoveredTiers`, the row "a covered tier whose command lacks {args} runs inside the tier's own command" failed.
- Both breaks were restored, the gate over `./internal/gatecli` and `./internal/gateslot` passed, and `git diff --stat` showed only the intended changes before the commit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the `test_cache` text of `template.yaml` lacked the `{args}` condition and the unsplit case: fixed as proposed.
- fix-consistency, LOW, `doc.go` stated the split unconditionally above its exception: fixed as proposed.
- fix-proposal, LOW, `summary.md` did not say the unsplit invocation reuses no cached result: fixed as proposed.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
