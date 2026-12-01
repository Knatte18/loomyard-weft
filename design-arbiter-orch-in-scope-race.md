# The arbiter and the orch both settle one Code-Review stop

`arbiter-orch-in-scope-race` · Note · bug, loom

## Seen (2026-12-01)

On 2026-11-30 a Code-Review stop got an in-scope finding (F4) recorded that the orch's own `--in-scope` call was refused for.
`RecordInScopeContinue` writes nothing on a refusal, so the most likely writer is the arbiter:
its stencil lets it run `lym loom circling continue --in-scope` with its own ids,
and it judged the same stop while the orch was settling it.

## Idea

Let only one of the arbiter and the orch settle a stop:
`circling continue` from the orch, or from the arbiter, is refused while the other holds the stop,
naming who holds it.
