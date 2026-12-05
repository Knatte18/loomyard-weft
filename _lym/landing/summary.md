# Farm: local budget re-run on refusal, slot change replaces the server

Two fixes to how the test farm behaves when it changes under a running call or server.

## A budget re-run the farm refuses runs on this machine

A tier run on the farm whose touched package is over its time budget re-runs that package on the farm, under the attempt's own lease.
When the farm could not start that follow-up run, such as when the farm listener began to drain after the attempt because the `lym` binary was replaced, the re-run judged no time.
The first farm time then stood as a budget finding that no second measurement had confirmed, and the call failed on it.

`rerunOnFarm` in `internal/gatecli/farmroute.go` now treats a follow-up run the farm cannot start as a fallback, not a void re-run.
It releases the farm lease, prints a line naming why the farm refused, and runs the narrowed re-run on local slots of its own through the new `rerunOnLocalSlots`.
That runs the call's shared build first when the tier opts into it and the call has not built yet, as the tier's local rerun after a farm attempt does.
The local time then judges the package as any re-run's does: within the budget it passes with a notice, and over it the finding names both measured times.
Only a re-run that can run on neither machine still leaves the first time standing, and its void names both causes.

## A farm start with another slot count replaces the running server

A running farm server kept the slot count it started with.
`lym gate farm start` started nothing while a farm was connected, and a later server start only joined the running server's pairings,
so a `gate.farm.slots` change reached the farm only once its server ended some other way.

- `farmwire.Handoff` gains an optional `slots` field: the slot count the starting server would offer. It is omitted when zero, so a server that predates it decodes it as before.
  The frozen part's rule in `internal/farmwire/doc.go`, and the field-name pin in `pairing_test.go`, now allow appended `Handoff` fields as they already did for `Hello`.
- `answerHandoff` in `internal/farmserve/handoff.go` drains the running server for a handoff that names another slot count, as it already did for another handshake version.
  The running server grants nothing new, ends once its active runs have, and the waiting start takes the lock and serves with the new count.
  A handoff that names no slot count joins on the version alone.
- `startFarmOverSSH` in `internal/gatecli/farmssh.go` now starts the farm's server while the connected farm offers another slot count than a `gate.farm.slots` above 0 names (`offersSlots`).
  A count of 0 keeps the farm's own count, so it never triggers a start.
- The start's notice now reads that the running server "speaks another handshake version or offers another slot count, so it drains".

### Design decisions

- The slot change applies through a drain and a fresh server rather than live over the pairing.
  The drain path already exists for a version change and is tested, while a live change would need a new message from the farm to every listener it serves.
- Going back from an explicit `gate.farm.slots` to 0 does not restart a connected farm, since the hub cannot know the count a farm picks for itself.
- A start's slot count is the one its server resolved, its default included, so a server started without `-slots` drains a running one that was started with another explicit count.

## Tests

- `farmroute_integration_linux_test.go` gains a row in which the farm refuses the budget re-run's follow-up run with the draining listener's reason.
  The package takes 5 s on the farm and 0.5 s in the prime, and the row requires one local attempt, no budget finding, and a re-run-under notice of 5 s first and 0.5 s in the re-run.
- `TestHandoff`'s drain case is now a table: one row for another handshake version, and one for another slot count.
  The slot row starts a server with 1 slot, starts a second with `-slots 2`, and requires the first to drain once its lease is released and the second listener's farm to offer 2 slots.
- `TestOffersSlots` covers the start's slot comparison.

## Merge danger

**Door:** two-way
**Blast radius:** farm
