# Report landed runs no gate verified

`unverified-completion-rate` · Note · enhancement, report, gate

## Seen (2026-12-01)

The orchestrator survey of October 2026 (Bernstein) reports the share of completions with no test or gate behind them.
`lym report` shows phase times and stops, but not whether a landed run's change was verified by a gate that ran its tests.

## Idea

A `lym report` view lists landed runs whose change no gate run covered,
such as a run whose every gate scope was empty or inert, or whose changed packages no tier ran,
with the rate per day.
