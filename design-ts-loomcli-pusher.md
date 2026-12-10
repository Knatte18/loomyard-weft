# loomcli tests: end the pusher in fixtures, one parent push flow, shared hubs for single-seam tests

`ts-loomcli-pusher` · Task · enhancement, loom, testkit · running · Friction-Reflect

## Aim

Cut `internal/loomcli`'s tier1 time by the measured waits and repeated setups,
ranks 2 and 5 of `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md` (section "internal/loomcli", Redesign steps 1, 3 and 4).

## The change

- A fixture that runs `lym` verbs ends the hub's `lym loom pusher` before it waits for the rest,
  so no test waits out the 10 s patience for a pusher a verb left running.
- `TestParentPush_PlainRunsOnThePrime` and its kin become one flow over a template of three or four pairs,
  the decision rows left to `internal/runpusher`'s tests.
- The single-seam tests share hubs: the seven that copy a hub for one seam check,
  the three that repeat one merge setup, and the approve and seed rows with their hub copies, become steps over a few hubs.
- Leave the queue and landing flows as they are: a later task redesigns them.

## Measure

Before and after: two tier1 calls a side, the package alone, the hub's gate status read before each call, figures in the change description.
