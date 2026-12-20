```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposed F1 fix, which the fixer carried out as proposed. It has two breakages.

**1. BLOCKING: `deadLoopStop` in `internal/shedverbs/loopwait.go`, the `case moved:` wording and the `skipped` rule**

On a run's first step, a step still in flight is reported as finished.

- **Seed:** `internal/loomshed/seed.go:55-60` writes `State: running`, an empty history and no `CurrentProducer`.
- **Pid record:** the loop copies that empty producer into it (`loop.go:492`).
- **Child:** it finds `started == false`, so the start write persists row 1 with the history still empty (`internal/shedengine/run.go:251-252`, `:334-337`). It then calls row 1's producer.
- **Loop killed during that call:** `moved` is true (`"B" != ""`) and `len(status.History) == 0`, so `skipped` is false.
- **Detail printed:** `step child under trace T started at , finished a row and moved the status file to <row 1>`.

No row has finished, row 1 is in flight, and "started at" names nothing. Before this fix, the same case at least named row 1 as in flight.

The review's rule, "any other last entry is a verdict", does not hold for the engine's start write, which moves the producer and records no entry. An empty `rec.CurrentProducer`, or a history that did not grow, has to count as the step being in flight. The new table rows never use an empty recorded producer.

**2. LOW: the same function, the `case skipped:` branch and its doc comment**

A skip does not always lead to a call, so a row that was never started can still be named as in flight.

- **Skip to the end of the run:** a skip with no `skipTarget` persists `StateDone` on the skipped row itself, with a last entry of `skipped` (`internal/shedengine/entry.go:57-61`). A chain such as A skipped, then B skipped with no target, leaves the producer at B.
- **Pause after a skip:** a pause request makes `routedState` persist `paused` at the skip target (`entry.go:63-70`).

A loop killed before the child's exit is recorded then prints `step B was in flight`, though no one called B. The status file's `State` is not `running` in both cases. A `running` check alone has its own corner: a producer that errors after a skip persists `failed` with that same last entry.

No throwaway repositories created.

Tool calls:
1. Grepped `RowAt`, `started` and `Status{` literals: the context lacked `RowAt` and the seed sites.
2. Read `run.go` 315-350, the loop's pid write and more seed sites: the context lacked the start write and what the pid record copies.
3. Read the `loomshed` and `battencli` seed literals: needed to confirm that a seeded status has an empty producer.
