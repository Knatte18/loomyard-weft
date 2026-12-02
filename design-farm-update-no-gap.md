# A farm takes a new server build without the 10-minute gap

`farm-update-no-gap` · Task · enhancement, farm, gate · running · Code-Burler-Review

## Seen (2026-12-02)

A farm takes at most one server update per `DefaultUpdateEvery` (10 minutes, `internal/farmserve/update.go`), a guard against callers of different builds swapping the farm back and forth.
Every caller sends the `lymfarm` installed beside the hub's `lym`, so a new build reaches the farm only through a deploy, and the guard only delays a deploy:
on 2026-12-02 Septim swapped at 19:04:56Z, and the deploy of ff14cb361 a minute later had to wait until 19:15Z, holding `farm-tmux-rest-diagnose` idle.

## Idea

Drop the gap: a farm takes a caller's build as soon as its runs drain, one update at a time as now.
