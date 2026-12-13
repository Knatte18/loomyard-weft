# Read a hub of another machine from its Bolt origin for cross-hub waits

`foreign-wait-origin-read` · Note · enhancement, board, dobby

Depends on: [`cross-hub-depends-on`](design-cross-hub-depends-on.md)

## Seen

A wait on another hub's entry, written `<hub shortname>:<slug>` in `depends_on`, is read from that hub's Bolt checkout on this machine.
The dobby finds the checkout through the machine record of hubs.
A write takes such a wait only for a hub `lym creel hubs` lists, and that verb lists this machine's hubs alone.
A hub whose runs land on another machine is read as its Bolt checkout here stands, which lags until something pulls it.

## Idea

Fetch the other hub's Bolt repository's origin on the dobby's queue pass, with no polling of its own,
and read `board.json` at origin's tip, writing nothing into that hub's checkout.
Let `depends_on` name a hub of another machine once some list of such hubs exists to judge the name by.
