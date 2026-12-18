<!-- This is the parent-review section of the Bouncer's judge prompt, for a round that asked the run's parent orch to review it.
     judgeCall reads it through stencilstore and appends it after the judge template's own text.
     It carries no markers, and includes the await-ready engine block of the judge's engine.
lym-stencil: sha256=e4156ff61f6691b0e33329a356ec2f5f8177dd156cc9ec6896c74345de87eaf2 build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->

## The parent orch's review

This round asked the run's parent orch to review the round's review and fixer report beside you.
Before you write any of the three output files, wait for the parent's answer:
run `lym loom parent-review await` {{template "engine-await-ready"}}

When it answers `ready: true` with `state: done`, read the parent's report at the path its `report` names.
The parent is the operator's delegate, so never overrule it:
every finding of a report that holds findings stands as an open finding of this round.
Such a report rules out `CONVERGED`, and lym refuses that verdict.
Name each of its findings by id in the focus file you write, so the next round's reviewer keeps it.

When the await answers any other state, or the report is satisfied, judge the round without the parent.
