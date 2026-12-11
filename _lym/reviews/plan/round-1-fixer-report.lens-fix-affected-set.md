```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F5:** `stepStopRunner` has three callers: `looparm.go:163`, `looparm.go:175` and `gotoresume.go:72`. The fix's text names all three, through the two wrappers `stopStepRuns` and `stopOrphanedStepRuns` and the direct `gotoresume.go:72` call.
- **F8:** Card 11's note now lists `areacli/inside.go:271` and `loomcli/wiring.go:707` and `:712`, and the older list is unchanged. The search turns up more unrouted sites inside this part's packages, but each falls under card 11's general statement that the results include such sites. None of the new text claims the list is exhaustive. Examples of the unrouted sites: `orchcli/cli.go:273`, `loomcli/looparm.go:212` (routed by card 8), `reedcli/placewindowchild.go:207`, `reedcli/watchdog.go:370`, `reedcli/list.go:93`, `orchroute/live.go:55`, `creelcli/delivery.go:139` and `orchcli/remotecontrol.go:360`. This is not a finding.
- **F1/F2:** The reed calls in `start.go` match the ones card 8 now names: `c.reed.Up` at `:679`, `c.reed.FollowRun` at `:695`, `c.reed.TmuxPath` and `c.reed.ShellPath` at `:712`, and `ensureStatusStrand` through `sharedbootstrap.go:406-433`. The branch sits before `c.reed.Up()`, so none of them runs in a tent.
- **F11:** The shuttle verb list appears at `overview.md:751` and `:2683`. The fix adds `join` at `:2683`. The `:751` list, which sits in the same file and is the one inside the shuttle feature entry, is covered by card 11's "shuttle feature entry names `lym shuttle join`" clause. That clause does not tell the executor to edit the verb list at `:751` itself.
- **Left unchecked:** F4, F6, F9, F10 (the creelcli line budget) and the F3 and F7 rulings. They are not sets under one key.

Calls made, with throwaway repositories created: none.
1. One combined Bash call (four greps): `stepStopRunner` callers, the reed-builder search, the `docs/overview.md` shuttle verb list and `c.reed.` in `start.go` and `sharedbootstrap.go`, since my context held none of these results.
