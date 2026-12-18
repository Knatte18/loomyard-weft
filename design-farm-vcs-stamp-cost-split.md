# Package costs differ by host through VCS stamping

`farm-vcs-stamp-cost-split` · Task · bug, gate, farm, testkit · starting · Worktree-Create

Depends on: [`scoper-none-silent-nested-module`](design-scoper-none-silent-nested-module.md)

## Seen

`internal/testkit/lymbin` costs 20 processes and 12 git calls on Septim's farm and 8 and 0 on Neve, on every branch.
Its tests build `./cmd/lym` three times.
On Septim each build stamps VCS info and runs git about four times, and costkit counts each git start as a process too.
The package baseline in `_bolt/.lym/gate/package-baselines.json` was recorded on Neve,
so every farm run of the package fails its budget; tmuxkit-closure-cut raised the baseline on 2026-12-18 to get past it.

## Idea

Make a package's cost the same on every host:
build the test binaries of lym with `-buildvcs=false` (or the same VCS setting on every host),
so a farm run counts what a local run counts.
Then lower the raised baseline back to the counts a farm run and a local run share.
