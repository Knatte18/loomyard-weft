# Gate run logs under Bolt are kept forever

`gate-runs-retention` · Note · enhancement, gate, cleanup

## Seen (2026-11-29, Neve)

`_bolt/.lym/gate/runs` held 13 GB of per-tier run logs and envelopes, the oldest from 2026-11-15.
`lym cleanup` lists no segment for them, so nothing ever removes them.

## Idea

Give gate run files a retention bound like the trace logs' and add them to `lym cleanup`'s `logs` segment,
keeping what `lym gate report` needs for its window.
