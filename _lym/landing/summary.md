# Farm: keep a refused build undone; the larger slot count holds

Two fixes in the farm path.

## A refused build no longer counts as done

`runBuild` set `buildDone` before it started the build's shell.
When the shell could not start, `rerunOnLocalSlots` turned the refusal into a void cause after that flag was set.
A later `shared_build` tier on the same call then ran without the build, where it should have run the build or been reported blocked.

`runBuild` now sets `buildDone` only once the shell has started.
A refusal leaves the build undone, so the next tier that opts into it runs it and meets the same refusal, which halts that tier with exit 1.
A new test, `TestBudgetRerunOnLocalSlots_ARefusedBuildLeavesTheBuildToTheNextSharedBuildTier`, covers the sequence:
a budget re-run whose build refuses, then a second `shared_build` tier.

## Two hubs no longer replace each other's farm server

Two hubs paired with one farm machine under different `gate.farm.slots` values replaced each other's farm server on every explicit `lym gate farm start` or `pair`, because any differing count made the running server drain.

A running farm server now keeps the larger of its own slot count and the one a start names:

- `answerHandoff` in `internal/farmserve` drains only when the handoff names more slots than the server offers (`handoff.Slots > s.opts.Slots`).
  A handoff naming fewer, equal or no slots joins the running server.
- `offersSlots` in `internal/gatecli` reports a connected farm as offering enough when it offers at least the configured count.
  `lym gate farm start` therefore starts nothing for a farm that offers more.
  A configured count of 0 is still satisfied, since every farm offers at least 0.
- `lym gate farm pair` prints a line, and returns it as `farm_slots`, saying which count holds.
  With `gate.farm.slots` at 0 it says a running server keeps its own count.
  Otherwise it says the running server keeps the larger count, and how to get a lower one.

A lower count takes effect only once the running server is stopped with `kill <pid>` as root on the farm machine and started again with `lym gate farm start`.

The comments, the help text of `lym gate farm start` and `pair`, the `gate.farm.slots` template comment, `docs/gate-farm.md` and `docs/overview.md` now state the larger-count rule in place of "another count".
In `internal/farmserve/handoff_integration_linux_test.go`, the join row now starts the first server with 2 slots and the second with 1, and checks the joined listener reports 2.
The drain row is renamed to name a handoff of more slots.
In `TestOffersSlots`, the `AnotherCount` row is renamed `FewerSlots`, and a new row covers a farm that offers more slots.

## Design decisions

- The larger count wins, not the machine layer's value, so no hub's start can shrink a server another hub sized up.
  The cost is that lowering a count needs a manual stop of the server.
- A start naming a count above the running server's still drains it and restarts at the larger count, as an explicit raise did before.

## To check by hand

- Not run: a two-hub pairing against a real farm machine.
  Pair two hubs with one farm under `gate.farm.slots` of 2 and 4 and confirm that the server offers 4 whichever hub starts last, and that `pair` prints the matching line.
- The build-refusal test skips on Windows, since its tier command is a POSIX shell command.

## Merge danger

**Door:** two-way
**Blast radius:** farm
