# Add the fabric, board and push bug-hunt report

Adds `docs/research/bug-hunt-fabric.md`, a code-read hunt for faults no test caught.
It covers `fabricengine`, `fabriccli`, `fabriccore`, `pushledger`, `runpusher`, `boardengine`, `boardserve`, `hubreconcile` and `gitexec`, and lists the report in `docs/research/README.md` under a new `bug-hunt` topic.
Every fault was confirmed by reading the code at `61479d0b2`, and nothing was run.

The twelve most harmful faults are filed as bug notes. The highest-ranked are:

- `board-note-slug-path-escape`: a note slug is never checked for `/` or `..`.
  Removing such a note deletes a `.md` file above the board directory.
- `anchor-resume-drops-edits`: resuming a killed anchor move resets and cleans the wired names at both anchors before its unsettled-source refusal runs.
- `droplocal-resets-unread-tip`: `DropLocal` resets a branch without re-checking the tip it tagged.
- `pull-replays-ended-runs`: an unreadable board tip makes a records pull replay ended runs' commits.
- `prune-failed-probe-reads-clean`: a failed dirtiness probe lets prune force-remove a records worktree.

The report also lists the faults left unfiled with the reason for each, the places read and found sound, and the files left unread.

## Design decisions

- Coverage is uneven and the report says so: about a third of `fabriccore`, and some `fabricengine` and `boardengine` files, were not read.
- Two doc faults a reader raised did not hold when checked, so the report names them as unconfirmed and files nothing for them.

## Merge danger

**Door:** two-way
**Blast radius:** docs
