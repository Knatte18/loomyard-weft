# Farm: keep a refused build undone; the larger farm slot count holds

This change fixes two defects in the gate farm.

## A refused build no longer counts as run

`runBuild` set `buildDone` before its refusal checks.
On most paths a refused build halts the call, so nothing came after it.
A budget re-run on local slots after a farm attempt is different: `rerunOnLocalSlots` turns the refusal into a void cause and the call goes on.
A later `shared_build` tier then found `buildDone` set and ran its command without the build, instead of building first.

`runBuild` now marks the build done only once its shell has started.
A build whose shell could not start, or that the memory cap refused at its start, leaves the build undone, so the next opted-in tier runs it before its command.
A build that started and failed still blocks later opted-in tiers as before.

`TestBudgetRerunOnLocalSlots_ARefusedBuildLeavesTheBuildToTheNextSharedBuildTier` drives a budget re-run whose build directory is missing,
then a second `shared_build` tier.
Before the fix, the second tier ran its command with no build.
After it, the second tier runs the build, which is refused again and halts the call.

## Two hubs no longer replace each other's farm server

One farm server runs per farm machine and serves every paired hub.
A start that found it running handed it the pairing, and the server drained for any handoff that named a slot count other than its own.
`offersSlots` on the hub side also required an exact match.
Two hubs paired with one farm machine under different `gate.farm.slots` values therefore drained each other's server on every explicit `lym gate farm start` or `lym gate farm pair`.

Now the larger count holds:

- `answerHandoff` drains the running server only for a handoff that names more slots than it offers.
  A handoff that names fewer slots, or none, joins the server and leaves its count as it is.
- `offersSlots` counts a connected farm that offers at least the configured count, so `lym gate farm start` starts nothing for a hub whose count is the smaller one.
- `lym gate farm pair` prints, and returns as `farm_slots`, a line naming the hub's `gate.farm.slots` and saying that the running server keeps the larger count.

The changed `TestOffersSlots` row and the join case of `TestHandoff` cover this.
In the join case, a second start that names fewer slots now joins the running server, whose count stays the same.
The drain case now names a larger count than the server offers.

### Design decisions

- The rule is "the larger count holds", not "the machine layer's count holds".
  The farm server cannot see a hub's config layers, and the larger count gives the same result whichever hub starts first.
- A lower count no longer takes effect through a start alone.
  It holds once the running server is stopped as root on the farm machine and started again.
  The `pair` line, the `start` help and `docs/gate-farm.md` all say so.
  Without this, a smaller count would drain the server again and the two hubs would keep replacing it.

## Merge danger

**Door:** two-way
**Blast radius:** farm
