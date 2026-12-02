# farmserve: take a caller's build as soon as the farm's runs drain

A farm took at most one server update per `DefaultUpdateEvery` (10 minutes), a guard against callers of different builds swapping it back and forth.
Every caller sends the `lymfarm` installed beside its hub's `lym`, so a new build reaches a farm only through a deploy, and the guard only delayed deploys.
A deploy one minute after a swap had to wait until the 10 minutes passed, and the work waiting on that farm sat idle.

The gap is gone.
A farm takes a caller's build as soon as its runs drain, still one update at a time.

## What changes

- `internal/farmserve/update.go`: `DefaultUpdateEvery` and `updateRefusal` are removed.
  `begin` now refuses only while the farm drains, for a build the update record holds as refused for good, or while another update is pending.
  It no longer closes the caller's connection at a lifting time, since no refusal lifts at a time any more.
- `updateRecord` drops its `Swapped` field, and `swap` no longer writes it.
  An update record that still holds `swapped` reads fine: the field is ignored.
- `internal/farmserve/serve.go`: `Options.UpdateEvery` is removed.
- `internal/farmserve/doc.go` describes the new behaviour.

## Design decisions

- Callers that run different builds can now swap a farm back and forth, each swap waiting for the runs to drain.
  Every caller sends the build installed beside its own `lym`, so this settles once the deploys do.
  The farm's own bound on one update at a time stays, and with it the hold that makes every new grant wait while an update is taken.
- The refusal for a cause on the farm machine keeps its retry span (`updateRetryAfter`), which is a different guard from the removed gap.

## Tests

- `update_test.go` loses the cases of the gap's refusal and its lifting.
- `TestUpdate` in `update_integration_linux_test.go` no longer expects the second hub's build to be refused for the gap.
  It redeploys the first hub with the second hub's build instead, and expects both hubs to reach it.
  Until the first hub's listener stops, the restarted farm may swap back to the first hub's old build, so the waits hold once both callers ask for the second hub's build.
- `addressBelowEphemeralPorts` now skips every port it returned earlier in the process, so tests of one process never share a port, and the first hub's listener can restart on its address.

## To check

- Run the integration suite (`update_integration_linux_test.go`) by hand; the swap-back race it tolerates is worth a look.

## Merge danger

**Door:** two-way
**Blast radius:** farmserve
