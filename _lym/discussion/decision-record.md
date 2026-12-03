## Goal

```markdown
## Why

`internal/fabricengine` replaced its narrow tests with a few broad flow tests and moved its rules into table rows of a pure core,
and its `tier1` package time fell from 155 s to about 6 s (`docs/research/speed/fabric-engine-redesign-2026-12.md`).
`internal/gatecli` is the slowest package the gate exempts from its time budget (`package_budget_exempt` in the hub's `gate.yaml`, 245 s).
This task gives it the same cut, under `PATTERN-test-speed`'s Test economy.

## What to do

- Measure the package's `tier1` time before the change: three runs of
  `lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1`, median of the package time.
- Replace the package's narrow tests that start real processes, repositories or gate runs with a few broad flow tests
  through its exported verbs, one per family of behaviour.
- A rule whose corners need tests moves into a pure function or table, tested by rows at tier 0,
  where it does not already live in such a part.
- Keep any test that guards against data loss or corrupted state, or that pins a bug that broke before.
- Measure again the same way, after.
- Lower the package's `package_budget_exempt` row to the measured time with headroom, or remove it when the package fits the default budget,
  with `lym config gate` from the prime: say so to the parent, which makes that change.

## Report

The change description gives the before and after medians, the top-level test count before and after,
and a list of the behaviours the deleted tests pinned that neither a broad test nor a table row still reaches.

## Run cap

Six timing runs of the package: three before, three after, each `--host local`; one rerun of a run that fails for a reason outside the change.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Timing runs and the farm test files

Decision: Granted: 3 before and 3 after runs of lym gate test --host local --tier 1 --no-carry ./internal/gatecli -- -count=1, one at a time in the foreground, plus at most 1 rerun of a run failing for a reason outside the change (7 calls at most). Every internal/gatecli farm*_test.go file stays untouched in this task, and the change description names that.

Rationale: The entry's run cap names these calls; farm-language-seam is changing those farm test files, so leaving them avoids a merge conflict, and their cut can follow once it lands.

### Added after Discussion (parent, 2026-12-03): The farm test files join the cut after farm-language-seam lands

Decision: Do the non-farm cut now, without the after runs. When the orch tells you farm-language-seam has landed, bring main into the task branch and cut the gatecli farm*_test.go files the same way, then take the three after runs. This replaces the earlier ruling that left the farm test files untouched. If farm-language-seam has not landed when the non-farm cut is done, say so to the orch and wait.

Rationale: The before run shows the farm tests decide the package time (56.6 s and 52.0 s against at most 14.8 s for any other test), so a cut without them would barely move the median the task is for; farm-language-seam is past its review and near landing.

### Added after Discussion (parent, 2026-12-03): One non-timing gate run before the after runs

Decision: The run may take one non-timing run, lym gate test --tier 1 ./internal/gatecli --host local, with up to two fix-and-rerun rounds, to shake out the new flows before the after runs.

Rationale: The new flows have not run yet; finding a failure before the timing runs avoids wasting them.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
