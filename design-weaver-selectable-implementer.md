# Weaver becomes a selectable implementer for real runs

`weaver-selectable-implementer` · Note · enhancement, weaver, loom, config

## Seen

The tapestry template's `implementer` key names `webster` as its only value (`internal/loomengine/tapestry.yaml`), so Weaver runs only in benches.
The bench of 2026-11-30 (`docs/research/weaver-tuning-bench.md`) ran the tuned Weaver (`dag` batch profile, ladder `sonnet[medium]`, `opus[medium]`) on one landed plan:
nine cards in four batches, all on the first rung, 28% cheaper in total and 45% less test time in the row than the earlier Weaver run.

## Operator decision (2026-11-30)

Weaver is to be selectable for real runs.

## Idea

Accept `weaver` as a value of `implementer`, settable in the hub config and per task through `run_settings` or a profile.
Webster stays the default until a bench with a quality review says otherwise.
Both implementer rows already run a guard so one run stays on one implementer (`internal/loomshed`).
