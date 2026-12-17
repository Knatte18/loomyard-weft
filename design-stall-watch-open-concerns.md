# Check the open concerns the stall watch landing left

`stall-watch-open-concerns` · Task · bug, dobby, orch, tender, hibernate · draft

Depends on: [`autonomy-full-module`](design-autonomy-full-module.md), [`entry-type-rule-set`](design-entry-type-rule-set.md)

## Seen

The landing of `stall-watch-fixes` (bb0b3edff) ran no integration run or live chase,
and its commit lists open concerns under "To check by hand":

- `internal/dobbyengine/chaseline.go`, `contracts/orchrole/role-chases.md`: the chase stencils know no repeat or wait.
- `contracts/orchrole/role-chases.md`, `internal/beamcli/chasewait.go`: the gate stall key holds a `|` and is unquoted in the wait command a chase line could suggest.
- `internal/dobbyengine/knockoff_test.go`, `internal/dobbyengine/runstall_test.go`: chase-count tests were loosened and could hide a repeat.
- `internal/dobbyengine/pausestall.go`: a lym pause stall keeps `HeldAt` after another pause covered it.
- `internal/dobbyengine/runnotice.go`: the child of a paused batten run may still go unread in some states.
- `internal/tenderengine/pause.go`: a plain pause leaves the lym reason on a live entry in some paths.
- `internal/dobbyengine/template.yaml`: the halt-chase minutes text may be stale.
- `internal/dobbyengine/knockoff.go`: a wait silences other stalls at the same place.
- `internal/hibernateengine/wake.go`: a wake-hold pause may carry no lym reason in some paths.

## Idea

Once the autonomy module rework lands, check each concern against the code as it then stands,
and fix those that still hold in one run; drop those the rework removed.
