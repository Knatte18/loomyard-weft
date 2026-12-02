# lym gate report shows gate fixer time, hand-backs and timeouts

`gate-report-fixer-episodes` · Note · enhancement, gate, loom

Depends on: [`fixer-outcome-record`](design-fixer-outcome-record.md)

## Seen (2026-12-02)

`fixer-outcome-record` keeps each gate fixer episode's start, end, outcome and reason, and `lym report` shows fixer time, hand-backs and timeouts from them.
Its entry asked for `lym gate report` to show them too; the run narrowed that away (review finding F5, accepted by the orch),
because the machine-local gate run records `lym gate report` reads hold no fixer episode.

## Idea

`lym gate report` reads the kept gate fixer records of this machine's runs and shows fixer time, hand-backs and timeouts beside each gate run.
