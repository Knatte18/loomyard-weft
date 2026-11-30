```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F2 change set agrees with its surroundings (consistency lens).

- **LOW**: `internal/kwinplace/flow.go`, the `Request.WhenPlaced` comment ("called once the placement of a window put in a desktop's grid has ended"). The rewritten sentence promises a call for every window put in a grid, but `Place` calls it only when `run.placedOn != ""`, which is set only after `run.record` succeeds.
  - A window whose apply succeeded and whose record failed is in the grid, yet gets no `WhenPlaced`.
  - The change set itself now separates these two states (`applied`: "moved into a desktop's grid, whether or not that was then recorded"; `placedOn`: "put and recorded"), and `AFailedRecordRunsNoCommandForAWindowMovedIntoTheGrid` drives that path.
  - The same imprecision is in `internal/kwinplace/doc.go` ("A window it put in a grid is then watched").
  - The comment should say the call is for a window put in a grid and recorded there.

I found no other stale twin of the "command runs only for a window not moved into a grid" rule. I checked the template, the `desktophook` package doc, the `reed window` help and header, the `place-window` header and Short, the `machinecli` doc, `docs/overview.md` and the change description.

Tool calls:
1. One `grep` plus `git status` over `kwinplace`, `reedcli`, `runproc`, `ideengine`, `machinecli` and `docs/overview.md` for wording about the window command. My context's earlier searches did not cover those phrasings.
