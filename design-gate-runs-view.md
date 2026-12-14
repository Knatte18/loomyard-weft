# Show local and remote gate runs in the HTML view

`gate-runs-view` · Task · enhancement, gate, farm, board

Depends on: [`fabric-pull-spins-after-rev-list`](design-fabric-pull-spins-after-rev-list.md), [`triage-intake-note-quiet`](design-triage-intake-note-quiet.md), [`lang-rust-row`](design-lang-rust-row.md), [`all-hubs-view`](design-all-hubs-view.md), [`dobby-recurring-tasks`](design-dobby-recurring-tasks.md), [`farm-two-machine-builds`](design-farm-two-machine-builds.md)

## Seen

No view shows the gate runs going on: which run of which task and tier is running, where, and how far it has come.
The board viewer's HTML view shows the board alone.

## Idea

A section of the HTML view lists the gate tier runs in flight and the ones just ended, with their worktree, tier, host and result:

- runs started on this machine, whether they run here or on a farm;
- runs other machines sent here, once a machine can serve as a farm for its peers (`lym-peer-mesh`).

On a machine that is only a farm, this section is the window that shows who runs what there.

## For the Discussion

- Which view gets the section: the board viewer (`internal/boardserve`),
  or the hub view that `docs/design/gui/spec.md` designs and that is not built.
  That spec already draws gate slots in its header and a farm panel with slot holders and a queue,
  but no list of ended runs.
- What "how far it has come" shows.
- The runs other machines send here need the peer farm, which does not exist yet.
