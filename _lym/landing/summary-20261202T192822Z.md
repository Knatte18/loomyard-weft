# A farm takes a caller's build as soon as its runs drain

The farm server took at most one self-update per ten minutes (`DefaultUpdateEvery`), a guard against callers of different builds swapping it back and forth.
Every caller sends the `lymfarm` installed beside its `lym`, so a new build reaches the farm only through a deploy, and the guard only delayed that deploy:
a deploy a minute after a swap waited out the rest of the ten minutes, with the farm granting the caller no run meanwhile.

The farm now takes the next update as soon as the last one ended.
It still takes one update at a time, waits for its active runs and provisions to end before the swap, and refuses for good a build whose probe failed.

## Changes

- `internal/farmserve/update.go`: `DefaultUpdateEvery` and `updateRefusal` are gone.
  `begin` refuses a build only when the update record lists it as refused for good.
  The update record no longer keeps the last swap's time, and a swap no longer writes it;
  a record an older server wrote still reads, since the stale `swapped` key is ignored.
- `internal/farmserve/serve.go`: `Options.UpdateEvery` and its default are gone.
- `internal/farmserve/doc.go`: the Update section drops the gap and the swap time from the record.
- `internal/farmserve/update_test.go`: the refusal table now drives `begin` over a record of refused builds,
  with a row that another build is taken at once.
  The test of a caller closed when its refusal lifts keeps only its retry-span case, since the gap case is gone.
- `internal/farmserve/update_integration_linux_test.go`: the two-hub update test waited for the first hub to read the gap's refusal.
  With no gap, two callers of different builds would swap the farm back and forth,
  so the test now redeploys the first hub's listener with the second hub's build and checks that both read the farm as provisioned at that build.
  The helper that picks a low loopback port now never hands one port to two tests of one process, since two tests now use it.

## Design decisions

- Two callers of different builds may now swap the farm back and forth, one update after the other.
  That is accepted: each caller's build comes from a deploy, so such a pair is a short overlap during a deploy, not a steady state.

## Merge danger

**Door:** two-way
**Blast radius:** farm
